# Pravega Health Check

## Summary
This PDP(Pravega Design Proposal) proposes a design of Pravega HealthCheck. It covers the requirements of the features, 
the main considerations and concerns behind the design, the system architecture, the Java API and the REST API of the 
framework, some typical integration and usage of HealthCheck on different levels, and the implementations of some HealthAspects.

### Readiness Check
The Readiness Check is invoked periodically to determine whether the target service instance should start receiving requests or not.
If Readiness Check fails, the service instance will not be killed; instead request routing mechanism just stops sendings service requests to the instance.

### Health Check (aka Liveness Check)
The Health Check is invoked periodically to determine whether the target service instance is functioning as expected.
If Heath Check failed, the service instance will be killed by management process, such as Kubernetes or system operator.

### HealthInfo Aggregation
HealthInfos are usually collected from various components, hence certain aggregation rules are needed to determine the 
health of each Health Aspect and the entire service instance.

### Main Considerations & Functional Requirements
<ol>
<li>Supports Health (Liveness) Check</li>
<li>Supports Readiness Check</li>
<li>Returned HealthInfo should contain both specific status for machine reading and details for human reading</li>
<li>The design should reflect the layered notion of Pravega Health - from individual unit (e.g. a segment container), to aspect (e.g. all the segment containers in an SegmentStore instance form an aspect),
 to individual service instance (e.g. one Segmentstore instance), up to the service level (e.g. all the Segmentstore instances as Segmentstore service)</li>
<li>REST API client interface</li>
<li>PULL mode - HealthCheck will only be invoked upon request from client</li>
<li>HealthInfo will be cached to reduce the consumption of system resource</li>
</ol>

### Architecture Diagram
![Architecture Diagram](https://user-images.githubusercontent.com/24516773/91490565-7f1b6a00-e867-11ea-9c4b-33c882eec30b.png)

## API of the HealthCheck Framework
### Kep Concepts of the Design
<ol>
<li>HealthInfo - Object to storage HealthCheck result, which is compriosed of status code and details</li>
<li>HealthUnit - smallest system component to provide HealthInfo</li>
<li>HealthAspect - An HealthAspect is comprised of zero, one or more HealthUnits with the same health concern.
e.g. all Segment Containers form a SegmentContainer HealthAspect; Metric HealthAspect may contain zero HealthUnit if metrics is turned off. There is one and only one HealthUnit to form System HealthAspect</li>
<li>Aspect Level Aggregation - HealthAspect must have an aggregation rule defined to aggregate potential multiple HealthInfos received to determine the overall healthiness of the aspect.
E.g. For SegmentContainer HealthAspect we could apply majority rule to determine the healthiness of Segment Container as an aspect</li>
<li>Instance Level Aggregation - with HealthInfo returned from all HealthAspects, the rule to determine the overall healthiness of the service instance</li>
<li>HealthRegistry - A container to hold references to all the HealthUnits. Upon HealthCheck request, the registry pulls all the HealthUnits for HealthInfo,
then aggregates HealthInfos on Aspect and Instance levels in order to return the final HealthInfo to HealthCheck client</li>
</ol>

### Basic Flow
<ol>
<li>Those system components with the ability to provide HealthInfo could create one or more <strong>HealthUnit</strong> objects and store them inside the component. 
The component needs to register HealthUnit objects upon component's initialization and unregister the HealthUnit objects upon the component's closure.</li>
<li>Each HealthUnit object created must specify which <strong>HealthAspect</strong> it is coming from</li>
<li>Upon HealthCheck request, <strong>HealthRegistry</strong> polls all the registered HealthUnits to retrieve <strong>HealthInfo</strong></li>
<li>After receiving all the available HealthInfo, <strong>Aggregation Rules</strong> are applied on HealthAspect level and the instance level to get the final HealthInfo</li>
<li>REST interface is provided to client</li>
<li>Each HealthCheck is also a <strong>metrics event</strong>, so user could view Healthcheck history and HealthInfo distribution at backend, such as Grafana</li>
</ol>

### Resource Analysis
Each HealthUnit only holds a HealthInfo Supplier lambda for returning HealthInfo. It doesn't hold other resources for HealthCheck purpose.<br/>
The HealthInfo Supplier should be implemented in a light and non-blocking way, using information immediately available to the component as much as possible.<br/>
HealthRegistry holds weak references to the registered HealthUnits, so if an HealthUnit becomes Garbege Collection available, 
it will also be removed automatically from HealthRegistry to prevent memory leaking.<br/>
HealthUnits are pulled periodically using separate thread, giving no burden to system components holding HealthUnit.<br/>
The final HealthInfo will also be cached, so HealthCheck is essentially throttled. By default we could set the internal to 10 seconds.<br/>
Given the above measurement and consideration, the HealthCheck process should be lightweight, non-blocking, using minimum memory and CPU resources.

### HealthCheck Java API
```java

@Data
public class HealthInfo {
    enum Status {
        /** The status of the concerned component is considered healthy */
        HEALTH,
        /** The status of the concerned component is considered unhealthy */
        UNHEALTH,
        /** The status of the concerned component is unknown, due to exception, or the healthcheck is not completed timely*/
        UNKNOWN
    }

    /*
     * The status of the HealthInfo
     */
    private final Status status;

    /*
     * The details of the HealthInfo
     */
    private final String details;
}

public enum HealthAspect {

    SEGMENT_CONTAINER ("Segment Container", healthInfos -> {return AggregationRules.majorityRule(healthInfos);}),
    SYSTEM ("System", healthInfos -> {return AggregationRules.noAggregation(healthInfos);}),
    CACHE ("Cache Manager", healthInfos -> { ... }),
    LONG_TERM_STORAGE ("Long Term Storage", healthInfos -> { ... });

    private final String name;
    private final Function<Iterable<HealthInfo>, HealthInfo> aspectAggregationRule;

    HealthAspect(String name, Function<Iterable<HealthInfo>, HealthInfo> aggregationRule) {
        this.name = name;
        this.aspectAggregationRule = aggregationRule;
    }

    public String getName() {
        return name;
    }

    public Function<Iterable<HealthInfo>, HealthInfo> getAspectAggregationRule() {
        return this.aspectAggregationRule;
    }
}

@Data
public class HealthUnit {

    final String healthUnitId;

    final HealthAspect healthAspect;

    final Supplier<HealthInfo> healthInfoSupplier;
}


public interface HealthRegistry {
    /**
     * Register an HealthUnit
     * @param unit
     */
    void registryHealthUnit(HealthUnit unit);

    /**
     * Unregister an HealthUnit
     * @param unit
     */
    void unregisterHealthUnit(HealthUnit unit);
}

```

### REST API
| request            | Response                                                                                  |
|--------------------|-------------------------------------------------------------------------------------------|
| /health            | {"health": 0}<br>{"health": -1}                                                           |
| /ready             | {"ready": 0}<br>{"ready": -1}                                                             |
| /healthDetails     | {"health status": -1,<br>"SegmentContainerAspect": "5 healthy, 1 unhealthy",<br>"SystemAspect": "memory 12G/16G",<br>"Long Term Storage Aspect": "ECS, storage full",<br>"Cache Aspect": "throttling at 10s"<br>"Operation Log":"Unknown"} |

## Implementations of HealthUnits and HealthAspects

### Demo System Component with Multiple HealthUnits
```java

public class DemoSystemComponent implements AutoCloseable {

    final String componentId;
    final HealthRegistry healthRegistry;
    final HealthUnit systemHealthUnit;
    final HealthUnit segmentContainerHealthUnit;

    public DemoSystemComponent(String id, HealthRegistry healthRegistry) {

        this.componentId = id;
        this.healthRegistry = healthRegistry;
        systemHealthUnit = new HealthUnit(this.componentId, HealthAspect.SYSTEM, () -> new HealthInfo(...));
        segmentContainerHealthUnit = new HealthUnit(this.componentId, HealthAspect.SEGMENT_CONTAINER, () -> new HealthInfo(...));
        this.healthRegistry.registryHealthUnit(systemHealthUnit);
        this.healthRegistry.registryHealthUnit(segmentContainerHealthUnit);
    }

    @Override
    public void close() {
        healthRegistry.unregisterHealthUnit(systemHealthUnit);
        healthRegistry.unregisterHealthUnit(segmentContainerHealthUnit);
    }
}
```
### SegmentContainer HealthAspect

### System HealthAspect

### Cache HealthAspect

### Long Term Storage HealthAspect

## Healthcheck Usages or Integrations
 Access Level            | Query Example                                                                                            | Response Example                                                    | Use Cases                                                       |
|------------------------|----------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|-----------------------------------------------------------------|
| Local                  | curl http://localhost:10080/healthy                                                                      | {"healthy": 0}<br>{"healthy": -1}                                   | Fundamental Healthcheck <br>for SegmentStore                    |
| Local                  | curl http://localhost:10080/ready                                                                        | {"ready": 0}                                                        | Fundamental Readiness Check<br>for SegmentStore                 |
| Local                  | curl http://localhost:10090/healthDetails                                                                | {"health": -1,<br> "details": "No Active SegmentContainer"}         | Fundamental Healthcheck<br>for Controller                       |
| K8S pod                | curl -v http://10.100.200.125:10080/healthy; curl -v http://10.100.200.125:10090/ready                   |                                                                     | Troubleshooting inside K8S                                      |
| Operator               | {LivenessProbe: exec: Command: <br>curl -v /healthy<br> ReadinessProbe: Exec: Command:<br> curl -v /ready|                                                                     | Operator exposes Pravega Liveness<br>and Readiness check to K8S |
| Service (CLI)          | health -[Segmentstore&#124;Controller&#124;All]                                                          | {"healthy": 0,<br> "details": "5 stores healthy, 1 store unhealthy"}| Service level healthcheck<br>aggregation                        |
| Database<br>(Influxdb) | SELECT health-check-events <br>from PravegaMetricsStore ...                                              |                                                                     | History and distribution of health<br>information available now |
| Metrics<br>(Grafana)   | Metrics backend User Interface                                                                           |                                                                     | Integration with BK/ZK metrics possible now                     |

## Discarded approaches
https://github.com/pravega/pravega/pull/1902

