# A blue-green deployment for services having background jobs

## Introduction

**The blue-green deployment** can be defined as a strategy, which is based on having two switchable environments. A new version of the application is introduced only to one of them without changing the previous one. It allows having a zero downtime deployment with a quick possibility to perform a rollback in case of defects in the newer release. To achieve this, two application stacks are maintained simultaneously - blue (inactive previous version) and green (active newer version).  When deployment is done to the former and is claimed as correct, then traffic is switched to the updated stack. If you want to read more: [link](https://martinfowler.com/bliki/BlueGreenDeployment.html)
