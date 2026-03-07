```mermaid
flowchart TD
    %% Phase 1: Entry Point - Mobile App to Gateway
    MobileApp(["📱 Mobile App"])

    MobileApp --> ReverseProxy["Reverse Proxy"]

    subgraph OpenShift["☸ OpenShift Platform"]
        OSRoute["OpenShift Route"]
        GatewayVNInfo["Gateway-VNInfo Pods"]
        OSRoute --> GatewayVNInfo
    end

    ReverseProxy --> OSRoute
```