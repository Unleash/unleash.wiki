# Next
- [ ] Authentication
  - [ ] Client authentication via tokens
  - [ ] Admin UI login
    - [ ] Okta support
- [ ] Metrics
  - [ ] API endpoint to collect metrics
  - [ ] UI presentation of metrics per feature toggle
  - [ ] Node client metrics
  - [ ] Java client metrics
- [ ] Subscriber details
- [ ] UI: Group / Host-based filter
- [ ] Scoped based queries from clients
- [ ] Use websockets to update Admin UI realtime, with notifications on what just changed. 


# 1.0.0 (eta 17.10.2016)
- [x] Support aggregate strategies ([#102](https://github.com/finn-no/unleash/issues/102))
   - [x] Java Unleash client ([unleash-client-java/issues/27](https://github.com/finn-no/unleash-client-java/issues/27))
   - [ ] Node.js Unleash client ([unleash-client-node/issues/10](https://github.com/finn-no/unleash-client-node/issues/10))
- [ ] New dashboard UI ([#153](https://github.com/finn-no/unleash/issues/153))
- [ ] New Unleash logo ([#93](https://github.com/finn-no/unleash/issues/93))
- [ ] Release strategy to make it easy to adopt unleash ([#116](https://github.com/finn-no/unleash/issues/116))
- [ ] Create bin file ([#150](https://github.com/finn-no/unleash/issues/150))

# [1.0.0-alpha.2](https://registry.npmjs.org/unleash-server/-/unleash-server-1.0.0-alpha.2.tgz)
- [x] Modularize the code
- [x] Remove FINN specific code and config
- [x] Make it possible to inject custom database-uri-resolver