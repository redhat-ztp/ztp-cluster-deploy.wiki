Have an ACM cluster up and running.

ACM can be deployed manually with the UI, or automatically using [https://github.com/redhat-ztp/ztp-cluster-deploy/tree/master/acm-hub](https://github.com/redhat-ztp/ztp-cluster-deploy/tree/master/acm-hub)

Once ACM is up and running, the manifests can be applied. Manifests are under [ https://github.com/redhat-ztp/ztp-acm-manifests ]( https://github.com/redhat-ztp/ztp-acm-manifests ), and need to be applied on ACM hub with:


`oc apply -k subscriptions/spokes_definitions`  
`oc apply -k subscriptions/base`  
`oc apply -k subscriptions/function/cu`  
`oc apply -k subscriptions/function/du`  
`oc apply -k subscriptions/sites/sample_site_cu_subscription`  
`oc apply -k subscriptions/sites/sample_site_du_subscription`  
