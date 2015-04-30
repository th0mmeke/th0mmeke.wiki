<!-- --- title: Technologies -->

## Cloud IDEs

- [Codebox](http://codebox.io)
  - Local workspace (the “CodeBox”) (256MB/512MB)
  - CodeBox is Ubuntu with sudo access
  - Local and cloud IDEs - but can only deploy to cloud in either case
- [Cloud9](http://c9.io)
  - Local workspace (128MB/512MB)
  - On OpenShift (RedHat) so RedHat VM - no sudo, no access to package management
  - Dev in Amsterdam/EU, HQ in SF
- [Codeio](http:codeio.com) (connections shaky)

## Flow-based programming

- [Introductory slide-set](http://www.slideshare.net/SamuelLampa/flow-based-programming-an-overview) by Samuel Lampa (end-2013)
- [J Paul Morrison's FBP pages](http://www.jpaulmorrison.com/fbp)

### Node.js FBP Tools
- [NoFlo](http://noflojs.org)
  - UI from [NoFlo-UI](https://github.com/noflo/noflo-ui) (or hosted by [FloHub](http://flowhub.io/))
- [Node-RED](http://nodered.org)
  - [Introduction to Node-RED by TechRepublic](http://www.techrepublic.com/article/node-red/)
- [JSFBP](https://github.com/laverdet/node-fibers)
- NodeBLU/OctoBLU - Node-RED dockerized for cloud

## Analytics

[Hive and Presto for large-scale data queries](http://thenewstack.io/airbnbs-airpal-reflects-new-ways-to-query-and-get-answers-from-hive-and-hadoop/)

## Service-as-a-Service
- http://opdemand.com - managed Deis
- https://objectrocket.com/ - managed Mongo and Redis

## PaaS

* AWS
* Google Cloud Platform
* Heroku (Force.com)
  - Slugs are executable images with all dependencies, run in Dynos (containers)
  - 2013 - required Amazon S3 or RDS for persistence, 2014 - now has Postgres Database-as-a-service
* https://www.apcera.com/
* Joyent, Modulus (Javascript PaaS)
* KimonoLabs (limited javascript PaaS, for data cleaning, api transformations)
* OpenStack
  -  Rackspace + HP + others - implementations not necessarily interoperable
* OpenNebula
* CloudFoundry - open source PaaS
  - Driven by Pivotal + others
* RedHat OpenShift (public or private Paas, plus open source version)
  - Code, environment, config plus one or more Cartridges deployed to containers called Gears
* Nodejitsu
* Apache Mesos + Marathon (Mesosphere - opensource) or JARVIS (Apple) or Aurora (Twitter) or Singularity (Hubspot)

## Docker PaaS

* [Panamax](http://panamax.io/) - Docker+Fleet+CoreOS, from CenturyLink Labs
* [Dokku](https://github.com/progrium/dokku) - very minimal one system PaaS - mini-Deis
* Deis
* [Google Kubernetes](http://kubernetes.io/)
* Marathon - built on Apache Mesos (init for Mesos) (at AirBnB, eBay etc)
* [Flynn](http://flynn.io) - deploys using Heroku buildpacks, git push to deploy
* ~~Dawn~~ - discontinued in favour of Flynn
* [Octohost](http://www.octohost.io/) - git push
* [Tsuru](http://tsuru.io) - git push, written in Go/Mongo, supports Heroku Buildpacks, from Globo in Brazil
* mist.io
* boatyard.io
* [Shipyard](https://github.com/shipyard/shipyard) - nice UI, container management, multiple engines (docker hosts)