A KES server provides a [`metrics`](https://github.com/minio/kes/wiki/Server-API#metrics) API endpoint that
exposes various server statistics - like how many client requests succeeded - in the [Prometheus exposition format](https://prometheus.io/docs/instrumenting/exposition_formats/). Therefore, one or multiple KES servers can be monitored by a Prometheus server.

To scrape the KES server metrics the Prometheus server has to have a client TLS certificate and the policy permission to access to [`metrics`](https://github.com/minio/kes/wiki/Server-API#metrics) API.
The following command will create a new (self-signed) client TLS certificate for a Prometheus server:
```sh
kes identity new --key prometheus.key --cert prometheus.crt Prometheus
```

Now, we have to add a policy to the KES server config file that grants Prometheus access to the metrics API endpoint:
```yaml
policy:
  allow:
  - /v1/metrics
  identities:
  - df7281ca3fed4ef7d06297eb7cb9d590a4edc863b4425f4762bb2afaebfd3258
```
> Please use the identity of your `prometheus.crt` instead of `df7281ca3fed4ef7d06297eb7cb9d590a4edc863b4425f4762bb2afaebfd3258`.

As the last step we have to configure Prometheus to use the TLS client certificate when scraping the KES metrics.
Therefore, we use the following Prometheus scrape config:
```yaml
global:
  scrape_interval:     15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: KES
    scheme: https
    tls_config:
      cert_file: prometheus.crt
      key_file:  prometheus.key
      # ca_file:   ""           # The CA that issued the KES server certificate or the KES server certificate itself - e.g. server.cert
    metrics_path: /v1/metrics
    static_configs:
      - targets: ['localhost:7373']
```

Once the KES server and the Prometheus server has been started, Prometheus should detect and display a new KES target.

#### Prometheus Metrics

| Metric                     | Type      | Description                                                              |
|----------------------------|-----------|--------------------------------------------------------------------------|
| `kes_http_request_success` | Counter   | Total number of requests that succeeded with the 200 OK HTTP status code |
| `kes_http_request_error`   | Counter   | Total number of requests that failed with an 4xx HTTP status code        |
| `kes_http_request_failure` | Counter   | Total number of requests that failed with an 5xx HTTP status code        |
| `kes_http_request_active`  | Gauge     | Number of currently active requests that aren't finished, yet            |
| `kes_http_response_time`   | Histogram | Histogram of the request-response latency in seconds                     |
| `kes_log_audit_events`     | Counter   | Number of the audit log events since the last restart                    |
| `kes_log_error_events`     | Counter   | Number of the error log events since the last restart                    |
| `kes_system_up_time`       | Counter   | Time the KES server has been up and running in seconds                   |