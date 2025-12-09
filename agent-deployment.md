---
title: "Lab1: Agent Deployment"
linkTitle: "Lab1: Agent Deployment"
weight: 100
description: >-
     Agent Deployment Lab |
---

## What you will learn
In this lab you will deploy a new Threat Simulator agent into the Branch security zone protected by the Palo Alto Networks Next-gen Firewall. As a part of this exercise, the intention is to:
* Understand how to deploy Threat Simulator agents.
* Understand how to use the firewall features to view the outbound connections initiated by Threat Simulator.
* Understand how to uninstall agents.
* Understand how to troubleshoot agent deployments and how to retrieve log files.

## Connecting to BRANCH-2
A virtual machine, BRANCH-2, running Amazon EC2 Linux has already been created to host the agent deployed in this part of the lab.
   * No other software was installed. The highlighted virtual machine uses the private IP address 10.0.2.102/24 and was placed in the Branch security zone of the NGFW in the 10.0.2.0/24 network subnet.
   * The firewall was preconfigured to allow SSH access on EIP2:223

Example connection (Linux/MacOS):
```shell
     ssh -i tslab.pem ec2-user@**EIP2**:223
     ssh -i tslab.pem ec2-user@3.52.3.52:223   ; If your **EIP-2** address was 3.52.3.52
```

{{< note >}}
Refer to the previous lab to retrieve the EIP2 address used by the NGFW on the E1/2 interface (WAN)
{{< /note >}}
  
![AWS Topology](/images/agent-deployment-topology.png "AWS Topology")

NGFW - Preconfigured NAT policies to allow inbound ssh access to BRANCH-2 (Rules 1-7) and outbound internet access (Rule #13):

![PAN-Screenshot](/images/agent-deployment-pan-screenshot-1.png)

Steps:
1. Use your browser to connect to Paloalto NGFW using firewall’s management interface EIP1 
```shell
     https://eip1 (admin/<password>)
```
2. Select Monitor -> Traffic to view all traffic allowed or denied by the firewall:

{{< note >}}
You can use the filter expression (addr.src in 10.0.2.102) to show all the outbound connections initiated during Threat Simulator’s agent installation
{{< /note >}}

```shell
     Example: https://eip1/#monitor::vsys1::monitor/logs/traffic 
```
![Monitoring Traffic on PAN](/images/PA_Monitor_Traffic.png "Viewing PAN Traffic")

3. Select the Device tab > Log Settings > Clear Traffic Logs and Clear Threat, URL, and Data Logs to clean all the traffic and threat logs from the firewall

![Log Settings](/images/Log_Settings.png "Changing Log settings on PAN")

4. Using your Google web browser, open https://threatsimulator.cloud and login using your assigned student ID and credentials.  Navigate to the **Agent** -> **Deployment** section.

5. Select the *Anywhere* option since this will work on any supported Linux O/S located anywhere to access to the Threat Simulator SaaS.

{{< note >}}
This page describes the deployment instructions for Threat Simulator. The procedure is agnostic to the underlying infrastructure and can be used in any environment, including public clouds.
{{< /note >}}

6. Use an SSH client to connect to the **BRANCH-2 agent** (10.0.2.102). You can use the public IPv4 address of firewall’s E1/1 external interface (EIP2). 
The SSH connection must use port 223 and a certificate-based authentication (PEM file).

| Virtual Machine/AWS Instance | Example Access|
|:----------------------------:|:-------------:|
| VM: BRANCH-2            | ssh -i tslab.pem ec2-user@eip2:223|

7. Follow the deployment instructions from Threat Simulator to install the agent and recommended name is **BRANCH-2** for easy identification. Copy the curl or wget from the Threat Simulator’s deployment page then paste it to the SSH terminal of the Linux VM where the agent needs to be installed.
 
{{< note >}}
Important: Some commands include the unique OrganizationID that is specific to your Threat Simulator account. Make sure you always copy the commands from your deployment instructions provided from your account and don't use the examples.
{{< /note >}}

![Branch Agent 2](/images/BranchAgent2.png "user is prompted for an agent name - use BranchAgent2")

![Confirm Deployment Account](/images/AccountDeployment.png "Confirm that the deployment is for your account (student-xx@keysight.com ")

8. Once the installation completes, you can use sudo docker ps -a to validate the Docker service and Threat Simulator containers are up and running. 

![Agent Installed](/images/AgentInstall.png "Agent installation completed")

{{< note >}}
Note: You should see 2 docker containers with the following name prefixes: **bpcseagent-** (Threat Simulator engine) and **ati-runner-** (Threat Intelligence runner).
{{< /note >}}

9. Switch to the Threat Simulator web user interface and navigate to the Topology and Agents screens to confirm the agents are successfully registered.

![Topology and Agents Screen](/images/TopologyAndAgents.png "Topology and Agents Screen")

## Troubleshooting

1.	Get the list of running containers:
     ```shell
          sudo docker ps -a 
     ```
     Use the output to identify the container ID of the container agent that has the prefix bpcseagent-
     {{< note >}}
     Tip: You can quickly retrieve the ID running a single command that prints the ID directly
     {{< /note >}}

     ```shell
          sudo docker ps -a | grep bpcseagent | awk '{print $1}'
     ```
2.	View the logs of the container 
     ```shell
          sudo docker logs <container ID> | more	
     ```
     Replace <container ID> with the ID of the container you want to target. The “| more” command allows you to display the log screen by screen. 

     ![: Example on how to identify the container ID for bpcseagent container and how to pull its corresponding logs](/images/IdentifyContainerID.png ": Example on how to identify the container ID for bpcseagent container and how to pull its corresponding logs")

3. Filter the logs and look for key information like the MQTT hostname and the domains that Threat Simulator agent will use during installation

     1. Example how to identify the destination MQTT server (AWS IoT Gateway)
          ```shell
               sudo docker logs <container ID> | grep "mqtt_host="
               ec2-user@ip-10-0-2-102:~$ sudo docker logs  ed422b94ec93 | grep "mqtt_host="

               Sample output:  mqtt_host="a3dy9ha3hlo1xn-ats.iot.us-east-2.amazonaws.com"
          ```

     2. Example how to identify all connections that use https
          ```shell
               sudo docker logs <container ID> | grep "https://"	
          ```
          Example for searching the logs for container ID ed422b94ec93 for string “https://”
          ```shell
               sudo docker logs ed422b94ec93 | grep -Eo "(http|https)://[a-zA-Z0-9./?=_%:-]*" | sort -u
              
               Sample output:
               https://api.threatsimulator.cloud
               https://tsprod-bpcloud-customers.s3.amazonaws.com
               https://www.amazontrust.com/repository
          ```

4. Use your Paloalto firewall to review the traffic logs (see Monitor > Logs > Traffic) that are reported by PAN during the agent deployment. Experiment with the following filters:
     ```shell
     ( addr.src in 10.0.2.102 ) 
     ( addr.src in 10.0.2.102 ) and ( action eq allow )
     ( addr.src in 10.0.2.102 ) and ( action eq deny )

     Append a condition to display only logs received after a date/time to eliminate 
     and ( receive_time geq '2020/05/18 20:55:52' )

     ```
     Try to answer the following questions:
     * Did any outbound connections get blocked by the firewall?
     * What port numbers does your agent used to communicate with the SaaS backend?
     * What domain names did you observe
     * Was the communication encrypted (secured)?

     ![Traffic Logs](/images/traf_logs.png "Traffic Logs")

##### Optional: Uninstalling the agent (using the method documented in the product)

Instructions to uninstall the agent are provided on your Threat Simulator Deployment screen for the On-Premises deployment: 
https://threatsimulator.cloud/security/deployment-how-to/deploy-on-premise.

To uninstall the agent run on the agent host the following command by replacing the agentname with the name your agent displays in the user interface (see Agents screen).

```shell
     bash agent-22.6.0.2882.run -- -u -n agentname
```
Example:
```shell
     bash agent-22.6.0.2882.run -- -u -n BRANCH-2
     sudo docker ps -a ; To verify that they don't exist anymore
```
##### Important Notes
* Your agent version may be different than the agent version shown in the example above
* You must delete the agent from the user interface to completely remove the agent
* Future agent deployment scripts will be enhanced to automatically remove the agent from the UI as well
* Uninstalling and removing the agent from the user interface will delete the associated scenarios and results from the web   user interface. 

##### Optional - Uninstalling the agent (forced method when previous approach fails)
This method documents the steps to forcefully stop all the running docker containers and remove their associated images from the host. Additional steps have been added (followed by comments) to help you understand how the operations are decomposed. Pay attention to the output of each command to understand the effect.

```shell
     sudo docker ps -a			
          ; shows all containers in any state
     sudo docker ps -a -q		
          ; returns only the list of container IDs
     sudo docker kill $(sudo docker ps -a -q)
	        ; first gets the list of all container IDs running on the host  $(sudo docker ps -a -q)
	        ; then executes the sudo docker kill <container ID> command for each container ID
     sudo docker ps -a
          ; compare the current output with the output from your first run of this command
          ; can you tell what is different?
     sudo docker container rm $(sudo docker ps -a -q)
          ; runs sudo docker container rm <container ID> to remove all docker containers
          ; when you have other containers running you can individually remove them using 
          ; sudo docker container rm <container ID> 
     sudo docker images
          ; shows the list of all docker images available on the host 
     sudo docker images -q
          ; shows only the image IDs from the previous command
     sudo docker image rmi $(sudo docker images -q)
          ; removes all docker images on the system based on the list of IDs
          ; returned by previous command
```
To remove all of the agent's containers:

```shell
sudo docker ps -aq | xargs docker stop
sudo docker ps -aq | xargs docker rm
```

All docker containers and corresponding images have been now removed from the host. You can use the following commands to confirm there are no images/containers left.

```shell
     sudo docker ps -a
     sudo docker images
```

{{< note >}}
You can now manually remove the uninstalled agent from the user interface (Agents screen > see quick actions > delete agent).
{{< /note >}}

## {{% heading "whatsnext" %}}
* Lab-2 [Web Browser Exploits](/docs/tutorials/agent-deployment-exec2/).





  
  
