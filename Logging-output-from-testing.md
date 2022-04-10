The Tuya driver makes a lot of logs (we'll cut these down before issuing the PR).
Temporarily, I've enabled a new define TUYA_MORE_DEBUG which calls fns to service MQTT and syslog logging after major Tuya events (normally these are called once per second).

The way I get logs from my device is using Node-Red, subscribe to stat/<name>/#, and append all output to a file.

Generally, it's not too hard to see what caused actions from logs, but it may be useful when expplaingin an issue to mark up the log with your exact actions.
