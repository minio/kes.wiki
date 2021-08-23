The Logs and Monitoring section provides information about what logs are produced by a KES
server and how you can monitor a KES server instance.

## Logs

In general, the KES server produces two different kinds of logs:
 - **Audit Log**  
   The audit log is a stream of audit log events. A KES server produces one audit
   log event for each [Server API](https://github.com/minio/kes/wiki/Server-API#api-overview)
   call. Such an event contains a timestamp, the API operation, the identity of the client
   making the request and other request-related information. An audit event may look similar to:
   ```json
   {
     "time": "2020-07-31T14:49:09Z",
     "request": {
        "path": "/v1/key/create/my-key",
        "identity": "3ecfcdf38fcbe141ae26a1030f81e96b753365a46760ae6b578698a97c59fd22"
     },
     "response": {
        "code": 200,
        "time": 387043
     }
   }
   ```
   > An audit event contains information about a client request, not the actual request
   > data itself. An audit event **does not** contain sensitive information.
 - **Error Log**  
   The error log is a stream of error log events. A KES server produces an error log event
   when it cannot satisfy a client request because some unexpected failure occurred - for
   example the KES server makes a request to the KMS and this request fails due to some network
   error.
   ```
    2020/07/31 17:19:47 vault: failed to read 'kv/my-key': Error making API request.
    URL: GET https://127.0.0.1:8200/v1/kv/minio/my-key
    Code: 503. Errors:
       * error performing token check: Vault is sealed
   ```
   In addition to an internal error or an error that occurs when talking to the KMS, a KES server
   also logs an error event when a client presents a TLS certificate but the KES server cannot
   validate it. In this case a KES server produces an error event similar to:
   ```
   2020/07/31 17:19:23 http: TLS handshake error from 127.0.0.1:54444: remote error: tls: bad certificate
   ```
   > Such an error event indicates that the KES server does not consider the client certificate as authentic.
   > This usually happens when certificate validation is enabled (`--auth=on`) and the client certificate has
   > not been issued by a CA trusted by the KES server.

***

By default, a KES server will write error events to `STDERR` and will not write audit events to `STDOUT` nor any other
location. This behavior can be changed by customizing the `log` section of the KES server config file:
```yaml
log:
  error: on   # By default, a KES server will write error events to STDERR.
  audit: off  # By default, a KES server will not write audit events to STDOUT.
```
> Setting `audit: on` causes the KES server to write audit events to `STDOUT`.  
> Please note that the KES server produces an audit event for each and every API operation
> such that setting `audit: on` will eventually flood `STDOUT`. 

In addition to writing audit and error events to `STDOUT` resp. `STDERR`, a KES server also provides
APIs for tracing audit and error events.

## Monitoring

A KES server exposes the [`/v1/log/audit/trace`](https://github.com/minio/kes/wiki/Server-API#Trace-Audit-Log)
API for tracing audit events and the [`/v1/log/error/trace`](https://github.com/minio/kes/wiki/Server-API#trace-error-log)
API for tracing error events. Since a KES server will produce an audit event for each client request, it
can be used to monitor the activities happening on a KES server instance.

For example, you can subscribe to the audit log of a KES server via the KES CLI:
```sh
export KES_SERVER=https://play.min.io:7373
export KES_CLIENT_KEY=$HOME/root.key
export KES_CLIENT_CERT=$HOME/root.cert

kes log trace
```
![kes log trace](https://raw.githubusercontent.com/wiki/minio/kes/images/KES-audit-log-trace.png)

### Prometheus

A KES server provides a [`metrics`](https://github.com/minio/kes/wiki/Server-API#metrics) API endpoint that
exposes various server statistics - like how many client requests succeeded - in the [Prometheus exposition format](https://prometheus.io/docs/instrumenting/exposition_formats/). Therefore, one or multiple KES servers can be monitored by a Prometheus server.

To scrape the KES server metrics the Prometheus server has to have a client TLS certificate and the policy permission to access to [`metrics`](https://github.com/minio/kes/wiki/Server-API#metrics) API.
The following command will create a new (self-signed) client TLS certificate for a Prometheus server:
```sh
kes tool identity new --key prometheus.key --cert prometheus.crt Prometheus
```

The identity of this client certificate can be displayed via:
```sh
kes tool identity of prometheus.crt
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