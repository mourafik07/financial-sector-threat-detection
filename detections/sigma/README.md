# Sigma rules

`fin05` and `fin07` use Sigma placeholders (`%swift_zone_hosts%`, `%swift_operators%`, `%in_scope_hosts%`) because host and account lists differ in every environment. Define them in a pipeline when converting:

```yaml
# placeholders.yml
name: site placeholders
priority: 10
vars:
  swift_zone_hosts: ["swift-gw01", "swift-ops01"]
  swift_operators: ["swift.operator1", "swift.operator2"]
  in_scope_hosts: ["cde-db01", "swift-gw01"]
transformations:
  - id: placeholders
    type: value_placeholders
```

```bash
sigma convert -t splunk -p placeholders.yml detections/sigma/
```
