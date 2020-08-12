# Pravega Healthcheck

## Summary
This PDP(Pravega Design Proposal) proposes a design of Pravega Health Check. It covers the requirements of the features, 
the main considerations and concerns behind the design, the architecture of the sub-system, the Java API of the HealthCheck 
fromework, the REST API of the HealthCheck, the typical integration and usages on various levels, and the implementations
of some HealthAspects.

### Main Considerations & Functional Requirements
<ol>
<li>Supports Health(Readiness) Check</li>
<li>Supports Aliveness Check</li>
<li>Returned HealthInfo should contain both specific status for machine and details for human reading</li>
<li>The design should reflect the layered notion of Pravega Health - from individual component (e.g. segment container), to aspect (e.g. a group of segment containers),
 to individual service instance (e.g. one running Segmentstore pod), and finally to service (e.g. all the Segmentstore instances as Segmentstore service)</li>
<li>REST API client interface</li>
<li>PULL mode - Healthcheck will only be invoked upon request from client</li>
</ol>

### Architecture Diagram
![Architecture Diagram](https://user-images.githubusercontent.com/24516773/89965838-a08f1b80-dc02-11ea-812e-1d6279febe5b.png)

## API of the HealthCheck Framework
### Kep Concepts
<ol>
<li>HealthInfo - Object to storage the final healthcheck result, which contains status code and optional details</li>
<li>HealthInfoProvider - A system component provides HealthInfo upon request</li>
<li>HealthAspect - Object to hold Aspect name, healthInfoProvider id and the function to supply healthInfo.
One or more HealthInfoProviders with same aspect name form an Health Aspect. This level is essential to judge aspect level health, on top of individual HealthInfoProvider's health. 
E.g. all SegmentContainers form a health aspect, and if majority containers are health, segment container aspect is considered healthy</li>
<li>HealthAspectAggregator - Utility class to handle aspect level aggregation of HealthInfo. E.g. if there are 3 health segment containers and 2 unhealthy containers, 
then SegmentContainer, as an aspect, is considered "healthy" assuming majority rule is used to determine the health of the entire aspect</li>
<li>HealthRegistry - A container to hold references to all the HealthInfoProviders. Upon healthcheck request, the registry queries all the providers to retrieve HealthInfo back;
in addition, it aggregate healthinfo per aspect before return the ultimate healthInfo for the entire service instance</li>
</ol>

### Basic Flow
<ol>
<li>Each system component with health concern implements <strong>HealthInfoProvider</strong> interface, in order to provide its healthInfo upon request.
HealthInfoProvider must register itself into HealthRegistry, and unregistry upon its close</li>
<li>Each <strong>HealthInfoProvider</strong> creates its own HealthAspect object</li>
<li><strong>HealthAspect</strong> holds the function to retrieve the healthinfo of its owning HealthInfoProvider</li>
<li>Upon healthcheck request, HealthRegistry triggers all the HealthInfProviders by Aspects to retreve <strong>HealthInfo</strong>; 
In addition, it also aggregate healthInfo per aspect; finally the healthinfo of the entire service instance is returned based on the health of all the aspects</li>
<li>REST interface is provided to client, with response in JSON format</li>
<li>Each HealthCheck is also a <strong>metrics</strong> event, so user could view Healthcheck history and health distribution at metrics backend, such as Grafana</li>
</ol>


### HealthCheck Java API
```java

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

    public HealthInfo(HealthInfo.Status status, String details) {
        this.status = status;
        this.details = details;
    }
}

public class HealthAspect {
    enum Name {
        SEGMENT_CONTAINER,
        SYSTEM,
        CACHE,
        LONG_TERM_STORAGE
    }

    private final Name name;
    private final String healthInfoProviderId;
    private final Supplier<HealthInfo> healthInfoSupplier;

    public HealthAspect(HealthAspect.Name name, String healthInfoProviderId, Supplier<HealthInfo> healthInfoSupplier) {
        this.name = name;
        this.healthInfoProviderId = healthInfoProviderId;
        this.healthInfoSupplier = healthInfoSupplier;
    }

    /**
     * Return the name of the health aspect
     * @return aspect name
     */
    public Name getName() {
        return this.name;
    }

    /**
     * Return the unique ID of this HealthInfoProvider
     * @return the healthInfoProvider ID
     */
    public String getHealthInfoProviderId() {
        return this.healthInfoProviderId;
    }

    /**
     * Each Health Aspect should provide an Supplier for HealthInfo
     *
     * @return HealthInfo supplier
     */
    public Supplier<HealthInfo> getHealthInfoSupplier() {
        return this.healthInfoSupplier;
    }
}

public interface HealthInfoProvider {

    /**
     * HealthInfoProvider provides healthInfo of the provider upon healthcheck request
     *
     * @return HealthInfo of the provider
     */
    HealthInfo getHealthInfo();
}

public interface HealthRegistry {

    /**
     * Register an HealthInfoProvider
     * @param provider
     */
    void registryHealthInfoProvider(HealthInfoProvider provider);

    /**
     * Unregister the HealthInfoProvider from the registry
     * @param provider
     */
    void unregisterHealthInfoProvider(HealthInfoProvider provider);
}

public class HealthAspectAggregator {

    /**
     * Given a group of HealthInfo determine the overall health situation using majority rule.
     *
     * @param healthInfos
     * @return the overall healthinfo
     */
    public static HealthInfo majorityRule(Iterable<HealthInfo> healthInfos) {
        int healthCount = 0;
        int unhealthCount = 0;
        StringBuilder builder = new StringBuilder();

        for (HealthInfo info: healthInfos) {
            if (info.getStatus() == HealthInfo.Status.HEALTH) {
                healthCount++;
            } else {
                unhealthCount++;
            }
            builder.append(info.getDetails());
        }

        return new HealthInfo(unhealthCount > healthCount ? HealthInfo.Status.UNHEALTH : HealthInfo.Status.HEALTH, builder.toString());
    }

    public static HealthInfo aggregate(HealthAspect.Name name, Iterable<HealthInfo> healthInfos) {
        if (name == HealthAspect.Name.SEGMENT_CONTAINER) {
            return majorityRule(healthInfos);
        } else {
            return new HealthInfo(HealthInfo.Status.HEALTH, "undefined yet");
        }
    }
}
```

### REST API
| request            | Response                                                                                  |
|--------------------|-------------------------------------------------------------------------------------------|
| /health            | {"health": 0}<br>{"health": -1}                                                           |
| /alive             | {"alive": 0}<br>{"alive": -1}                                                             |
| /healthDetails     | {"health status": -1,<br>"SegmentContainerAspect": "5 healthy, 1 unhealthy",<br>"SystemAspect": "memory 12G/16G",<br>"Long Term Storage Aspect": "ECS, storage full",<br>"Cache Aspect": "throttling at 10s"<br>"Operation Log":"Unknown"} |

## Health Aspect Implementations

### SegmentContainer Health Aspect
```java

public class SegmentContainer implements HealthInfoProvider, AutoCloseable {

    final HealthRegistry healthRegistry;
    final HealthAspect healthAspect;

    public SegmentContainer(String id, HealthRegistry healthRegistry) {
        this.healthRegistry = healthRegistry;
        this.healthAspect = new HealthAspect(HealthAspect.Name.SEGMENT_CONTAINER, id, () -> new HealthInfo(HealthInfo.Status.HEALTH, "OK"));
        this.healthRegistry.registryHealthInfoProvider(this);
    }

    @Override
    public HealthInfo getHealthInfo() {
        return healthAspect.getHealthInfoSupplier().get();
    }

    @Override
    public void close() {
        healthRegistry.unregisterHealthInfoProvider(this);
    }
}
```
### System Health Aspect

### Cache Health Aspect

### Long Term Storage Health Aspect

## Healthcheck Usages or Integrations
 Access Level           | Query Example                                                                                            | Response Example                                                    | Use Cases                                                       |
|------------------------|----------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|-----------------------------------------------------------------|
| Local                  | curl http://localhost:10080/health                                                                       | {"health": 0}<br>{"health": -1}                                     | Fundamental Healthcheck <br>for SegmentStore                    |
| Local                  | curl http://localhost:10080/live                                                                         | {"liveness": 0}                                                     | Fundamental Liveness Check<br>for SegmentStore                  |
| Local                  | curl http://localhost:10090/healthDetails                                                                | {"health": -1,<br> "details": "No Active SegmentContainer"}         | Fundamental Healthcheck<br>for Controller                       |
| K8S pod                | curl -v http://10.100.200.125:10080/health; curl -v http://10.100.200.125:10090/health                   |                                                                     | Troubleshooting inside K8S                                      |
| Operator               | {LivenessProbe: exec: Command: <br> curl -v /live<br> ReadinessProbe: Exec: Command:<br> curl -v /health |                                                                     | Operator exposes Pravega liveness<br>and readiness check to K8S |
| Service (CLI)          | health -[Segmentstore&#124;Controller&#124;All]                                                          | {"health": 0,<br> "details": "5 stores healthy, 1 store unhealthy"} | Service level healthcheck<br>aggregation                        |
| Database<br>(Influxdb) | SELECT health-check-events <br>from PravegaMetricsStore ...                                              |                                                                     | History and distribution of health<br>information available now |
| Metrics<br>(Grafana)   | Metrics backend User Interface                                                                           |                                                                     | Integration with BK/ZK metrics possible now                     |

## Discarded approaches
https://github.com/pravega/pravega/pull/1902

