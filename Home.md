# A blue-green deployment for services having background jobs

## Introduction

**The blue-green deployment** can be defined as a strategy, which is based on having two switchable environments. A new version of the application is introduced only to one of them without changing the previous one. It allows having a zero downtime deployment with a quick possibility to perform a rollback in case of defects in the newer release. To achieve this, two application stacks are maintained simultaneously - blue (inactive previous version) and green (active newer version).  When deployment is done to the former and is claimed as correct, then traffic is switched to the updated stack. If you want to read more: [link](https://martinfowler.com/bliki/BlueGreenDeployment.html)

When the new version is deployed we would like to prevent using the inactive stack for the live traffic. Using an old version of the application and the new one at the same time can result in some system inconsistency. It might cause unexpected errors, which can be hard to find and resolve.

In case of rollback, the blue version (the previous one) should become active and it should be used for the whole production traffic. In contrast to the newest version of service which ought to be converted to the idle state and stops processing and accepting incoming requests from clients. 

When web services with an HTTP based communication are concerned, it could be easily achieved using a load balancer. It decides to which stack the incoming traffic should be forwarded. To have a possibility to make a quick rollback, the old stack still runs in the background. It means that requests are not forwarded to inactive stack. However, some background processes could still be running.

## Problem definition

**The problem is how to prevent the inactive stack from running background jobs, which uses old business logic, like processing events from message broker. What is more, we also would like to have a possibility to make a rollback to the previous version for**
**background processing.**

***

![Initial state - only one (active) stack is deployed](https://github.com/okarmus/blue-green-doc/blob/master/blue_green_queue_1.svg)

**img 1. initial state - only one (active) stack is deployed**

![New stack is deployed - it is inactive (blue), yet](https://github.com/okarmus/blue-green-doc/blob/master/blue_green_queue_2.svg)

**img 2. new stack is deployed - it is still inactive (blue)**

![Stacks are switched - new version becomes active (green)](https://github.com/okarmus/blue-green-doc/blob/master/blue_green_queue_3.svg)

**img 3. stacks are switched - new version becomes active (green)**

## Possible solutions

### Turning off inactive stack

The most obvious approach to tackle the problem is to just shut-down applications for the blue stack. It will certainly disable background processing, but also, it has some drawbacks and limitations.

 1. Rollback takes more time because the inactive stack has to be started. It causes that the newest version will still work until the old one is started - it can not be stopped until the latter stack is started. A latent defect introduced in the new version will stay longer on production.

 2. Very often to achieve high availability, services, especially REST, are serving some kind of health check. When such service is turned off, we can’t longer monitor what its status is. If in the meantime, a machine on which our application is deployed faces some hardware issue, like lack of memory won’t be noticed. It implies that during a rollback our service won’t start and the whole failover will finish unsuccessfully

 3. Deployment is more complicated, because decisions, like when to turn off application has to be made and when background jobs have to be started in new services. Deployment tool needs to take care of this problem. It might increase potential points of failures during the process. Undoubtedly, infrastructure testing is much more complex than testing application code. It makes the bulletproof releasing method harder to ensure.

 4. In case of immutable infrastructure, any manipulation in already deployed nodes violates the idea of not changing anything. 

 5. When the application is simply turned off, HTTP requests which are handled are rigorously terminated. The client might receive a timeout or server error.

Nevertheless, in some cases, it is far enough to use that idea. It does not introduce any additional infrastructure or components to maintain blue-green deployment. Only deployment tool and your infrastructure provider is needed.

### Separating background jobs stack from HTTP layer

Another possible solution to that problem could be a division of the system into the service responsible for serving HTTP traffic and one or more applications responsible for background jobs. With such approach a WEB part could be deployed using blue/green - load balancer will be responsible for forwarding request to active stack. Background jobs could be deployed omitting that strategy. For example, old applications will be removed before the new one is created.

This is the simplest solution, which does not require any additional infrastructure deployed.  Moreover, there is no need to add complexity to the deployment process.

On the other hand, there are some drawbacks and concerns, which has to be considered:

1. Background processes have to communicate with the web-facing service somehow. It could be done via some internal REST endpoint, but it has an impact on performance. Integration could also be done via a database, which might cause problems in the future evolution of the system.

2. When application responsible for handling background process is redeployed, the old version must be stopped before the new one is started. Due to that fact, there is a downtime during deployment. Nonetheless, small downtime in background processes is acceptable in eventually consistent architecture.

### Using cluster coordinator

In this solution, the additional infrastructure is used in order to coordinate deployment and decides when background processes should be stopped or started.

**To make it doable, below assumptions are necessary:**

1. Services are deployed as a part of the same stack and share the same stack identifier. The identifier is returned via the system status endpoint.  

example response: 
```
{
     "stackId": "test-service-1514540944",
     "dbStatus": "HEALTHY",
     "timestamp": 1514650922330
}
```

2. Additional centralized service is deployed. It is responsible for keeping information about the currently active stack identifier. Moreover, all services are able to obtain this information from centralized service. Also, it is possible to change active stack identifier and notify services about that.

3. Another helper service asks for system status via load balancer and receives active stack identifier. It compares information in system status with the stack identifier kept in the centralized service. When both values are different, it updates centralized service with a new active stack identifier.

4. Every service has stack identifier and listens to changes made in centralized service. In that scenario, when identifiers differ each application should gently stop background processes. It is worth mentioning that background jobs are not invoked until service receives an information that it belongs to the active stack.

The bigger picture of that design could be reduced to maintaining information about the active stack and reacting when such information is updated.

**Implementation of solution with uses cluster coordinator**

When it comes to the implementation of that solution, below technology stack might be used:

* [Apache Zookeeper](https://zookeeper.apache.org/) - as a centralized service for keeping and updating information about the currently active stack. It is accessible by any deployed service.

* [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) - as service for constantly checking stack identifier via system status endpoint and comparing it with the value held in Zookeeper. It can be configured to be periodically invoked using [AWS Scheduled Events](https://docs.aws.amazon.com/lambda/latest/dg/with-scheduled-events.html) 

* [Twitter ZK Util](https://github.com/twitter/util/tree/develop/util-zk) - a Scala library which acts as a client for Zookeeper. It is used in services to communicate and synchronize them with a current configuration.

The whole infrastructure is set up on the AWS cloud with the usage of [Ansible](https://www.ansible.com/), [Packer](https://www.packer.io/ ) and [CloudFormation](https://aws.amazon.com/cloudformation/) for provisioning.  For the purpose of this post, details regarding infrastructure and deployment are omitted. Let’s assume that the Zookeeper is set up and running as a cluster of 3 nodes.


![Current configuration2](https://github.com/okarmus/blue-green-doc/blob/master/coordination_1.svg)

**img 4. current configuration**

![New version deployed2](https://github.com/okarmus/blue-green-doc/blob/master/coordination_2.svg)

**img 5. new version deployed**

![Zookeeper updated2](https://github.com/okarmus/blue-green-doc/blob/master/coordination_3.svg)

**img 6. Zookeeper updated**

**CloudFormation snippet for AWS Events**

This event is invoked in a periodic manner to trigger AWS Lambda which will check current state of services and Zookeeper configuration.

```
 "WatchActiveClusterEventRule": {
      "Type" : "AWS::Events::Rule",
      "Properties" : {
        "Description" : "Watch active cluster changes",
        "ScheduleExpression": "rate(1 minute)",
        "State" : "ENABLED",
        "Targets" : [
          {
            "Id": "TargetLambda",
            "Arn": "{{ zookeeper_watch_lambda_arn }}",
            "Input": "{ \"statusEndpoint\": \"{{ service_status_endpoint }}\" }"
          }
        ]
      }
    },
    "PermissionForWatchActiveClusterEventRuleToInvokeLambda": {
      "Type": "AWS::Lambda::Permission",
      "Properties": {
        "FunctionName": "{{ zookeeper_watch_lambda_arn }}",
        "Action": "lambda:InvokeFunction",
        "Principal": "events.amazonaws.com",
        "SourceArn": { "Fn::GetAtt": ["WatchActiveClusterEventRule", "Arn"] }
      }
    },

```
 

**Lambda code**

It is written in JavaScript and uses [ZKJS](https://github.com/dannycoates/zkjs) library to communicate with Zookeeper.
Also, requests are made in the asynchronous fashion.

Lambda is invoked periodically and performs the following logic:
* it calls zookeeper in order to get the currently active stack identifier
* it calls system status endpoint in order to get information about the stack identifier known to application
* it compares both values and informs zookeeper that identifier has changed

```
var ZK = require('zkjs');
var async = require('async');
var request = require('request');

var config = {
    hostA: process.env.HOST_A,
    hostB: process.env.HOST_B,
    hostC: process.env.HOST_C,
};

var zk = new ZK({
    hosts: [config.hostA, config.hostB, config.hostC],
    root: '/',
    timeout: 30000,
    requestTimeout: 5000,
    maxReconnectAttempts: 3,
    retryPolicy: ZK.retry.no(),
    retryOn: ZK.errors.RETRY_DEFAULTS
});

exports.handler = (event, context, callback) => {
    console.log('Got event: ', event);

    var statusEndpoint = event.statusEndpoint;
    var node = '/ActiveStack';

    async.waterfall([
        start,
        getCurrentValue(node),
        updateValueIfDifferent(node, statusEndpoint),
        close
    ], (err, res) => {
        if (err) {
            console.log('Error: ', err);
            callback(err);
        } else {
            console.log('OK');
            callback(null, 'OK');
        }
    });
}

function start(next) {
    zk.start((err) => next(err));
}

function close(next) {
    zk.close();
    next(null);
}

function getCurrentValue(node) {
    return (next) => {
        zk.get(node, (err, data, zstat) => next(err, data.toString(), zstat.version));
    };
}

function updateValueIfDifferent(node, statusEndpoint) {
    return (currentValue, currentVersion, next) => {
        request(statusEndpoint, (error, response, body) => {
            if (!error) {
                console.log('Got HTTP response with status code ', response.statusCode, ': ', body);

                var newValue = JSON.parse(body).clusterId;

               if (currentValue === newValue) {
                    console.log('Node ', node, ' is already up to date with value ', currentValue);
                    next(null);
                } else {
                    console.log('Node ', node, ' is outdated with value ', currentValue, ', setting new value ', newValue);
                    zk.set(node, newValue, currentVersion, (err) => next(err));
                }
            } else {
                console.log('Failed to get system status: ', error);
                next(response.statusCode);
            }
        });
    };
}

```

**Zookeeper monitoring code** 

An example of code how integration with Zookeeper could be achieved using  [Twitter ZK Util](https://github.com/twitter/util/tree/develop/util-zk). For the simplicity, configuration of variables and client has been hardcoded.

```
import com.twitter.conversions.time._
import com.twitter.util.{Future, JavaTimer, Try}
import com.twitter.zk.{ZNode, ZkClient}
import org.apache.zookeeper.{CreateMode, KeeperException, ZooDefs}

import scala.collection.JavaConverters._

object Monitor {
  implicit val timer: JavaTimer = new JavaTimer(true)
  val nodePath = "/ActiveStack"
  val stackId = "V2"
  val client: ZkClient =
    ZkClient("localhost:2181", Some(5.seconds), 30.seconds)
      .withMode(CreateMode.EPHEMERAL)
      .withAcl(ZooDefs.Ids.OPEN_ACL_UNSAFE.asScala)

  def startMonitoring() : Unit = {
    monitorNode(client(nodePath))
  }

  private def monitorNode(node: ZNode): Unit = {
    node
      .getData()
      .onSuccess(monitor)
      .onFailure(createNodeAndMonitorOrFail)
  }

  private def monitor(data: ZNode.Data): Unit = {
    data.getData
      .monitor()
      .foreach(onActiveStackIdChange)
  }


  private def onActiveStackIdChange(change: Try[ZNode.Data]): Unit = {
    change
      .map(data => new String(data.bytes))
      .foreach(applyActiveStackIdChange)
  }

  private def applyActiveStackIdChange(activeStackId: String): Unit = {
    if (activeStackId == stackId) {
      ensureBackgroundProcessesAreRunning()
    } else {
      gentlyStopBackgroundProcesses()
    }
  }

  private def createNodeAndMonitorOrFail(error: Throwable) =
    error match {
      case _: KeeperException.NoNodeException => createNode().onSuccess(node => monitorNode(node))
      case _ => throw error
    }

  private def createNode(): Future[ZNode] = {
    client.apply(nodePath)
      .create()
      .onFailure(error => throw error)
  }
}

```

Solution disadvantages:
 * partition tolerance - what to do in case of split brains
 * maintainability of zookeeper
 * vendor locking to AWS lambda - seriously 
 * distributed programming is hard

**Possible improvements:**

* notifications instead of polling

In the proposed solution, AWS Lambda is used in order to check periodically if the new version has been deployed. Instead, Lambda could be notified about deployment/rollback using SNS. Information could be sent to SNS by the deployment tool.

* waiting for all inactive listeners

There is a small possibility that for a short period of time both stacks will listen for incoming events from the queue. It might happen when new stack will be notified that it can start background jobs and the old one will not receive a message about infrastructure change. For example due to network problems. 

It could be improved by keeping information about active nodes in the Zookeeper’s ActiveNodes path. When Lambda notices the infrastructure change it might set the active stack to some undefined state. Then, the old services will stop their background process and inform Zookeeper about it. Zookeeper will remove services from ActiveNodes path. When all services are removed from AciveNodes path then an additional Lambda, which will be set active stack identifier to the one corresponding to newly deployed stack - causing it to start its background processes. 

The disadvantage of this solution is that it adds additional complexity to infrastructure and makes it more distributed with more potential points of failure.