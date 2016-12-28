# Next
- [ ] Authentication
  - [ ] Client authentication via tokens
  - [ ] Admin UI login
    - [ ] Okta support
- [ ] UI: Group / Host-based filter
- [ ] Scoped based queries from clients
- [ ] Use websockets to update Admin UI realtime, with notifications on what just changed. 


# 2.0.0 (eta 31.12.2016)
We have an alpha version ready: https://www.npmjs.com/package/unleash-server

- [x] Client registration details ([#124](https://github.com/Unleash/unleash/issues/124))
- [x] Client metrics
  - [x] API endpoint to collect metrics ([#124](https://github.com/Unleash/unleash/issues/124))
  - [x] UI presentation of metrics per feature toggle  ([#124](https://github.com/Unleash/unleash/issues/124))
  - [X] Node client metrics
  - [x] Java client metrics ([java-client#3](https://github.com/Unleash/unleash-client-java/issues/3))
- [x] Support aggregate strategies ([#102](https://github.com/finn-no/unleash/issues/102))
   - [x] Java Unleash client ([unleash-client-java/issues/27](https://github.com/finn-no/unleash-client-java/issues/27))
   - [x] Node.js Unleash client ([unleash-client-node/issues/10](https://github.com/finn-no/unleash-client-node/issues/10))
- [x] New dashboard UI ([#153](https://github.com/finn-no/unleash/issues/153))
- [x] New Unleash logo ([#93](https://github.com/finn-no/unleash/issues/93))
- [x] Release strategy to make it easy to adopt unleash ([#116](https://github.com/finn-no/unleash/issues/116))
- [x] Create bin file ([#150](https://github.com/finn-no/unleash/issues/150))
- [x] Migrations done by unleash-server internally (no external setup required)
- [x] Applicatons overview. Which applications have registered themselves, what strategies do they support, and which toggles do they use?
- [ ] Testing phase (status: in production at FINN)

# [1.0.0-alpha.2](https://registry.npmjs.org/unleash-server/-/unleash-server-1.0.0-alpha.2.tgz)
- [x] Modularize the code
- [x] Remove FINN specific code and config
- [x] Make it possible to inject custom database-uri-resolver