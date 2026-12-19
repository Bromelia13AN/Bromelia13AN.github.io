[← Selected projects](../../README.md) · [Underground Suzhou →](../underground-suzhou/)

# NetGuardian

**Software-defined networking** · Python · Mininet · Ryu · OpenFlow 1.3 · Team project · 2026

Could a controller temporarily block one host while keeping the same service available to an administrator? Our team tested that question in a virtual network with three switches and eight hosts.

**My contribution** was to present the detection, mitigation and recovery experiment. I explained how we checked the controller’s decision against what the hosts could actually reach.

## From alert to recovery

```mermaid
flowchart LR
    A[Observe new flows] --> B[Raise alert]
    B --> C[Install temporary rule]
    C --> D[Check both hosts]
    D --> E[Rule expires]
    E --> F[Verify recovery]
```

In the integrated demonstration, we checked the same server from two hosts. The temporary rule expired automatically after 15 seconds.

| When | Path to server h7 | Ping replies | Interpretation |
| --- | --- | ---: | --- |
| Rule active | Restricted host h8 | **0 / 2** | Traffic blocked |
| Rule active | Administrator h1 | **2 / 2** | Access preserved |
| After expiry | Previously restricted host h8 | **2 / 2** | Access restored |

## How quickly did the controller respond?

A separate batch of **five lab runs** measured two intervals.

| Measurement | Mean | Range |
| --- | ---: | ---: |
| Start of test traffic to alert | **1.501 s** | 0.954–2.877 s |
| Alert to matching OpenFlow Barrier Reply | **3.367 ms** | 3.006–3.764 ms |

The Barrier Reply confirmed that the switch had processed the rule change. The host probes answered a separate question about packet delivery. That distinction is why we checked both.

The timing results apply to this virtual topology and workload. A useful next experiment would vary the polling interval while keeping the traffic pattern fixed.
