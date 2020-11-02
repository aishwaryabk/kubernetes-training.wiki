The current SERT script needs to be enhanced as the need to install some tools when testing v3.5.5.

**Internal validating CASE bundle airgap**       
epic for 3.5.5 release         
_steps_ :-         
•	have clusters, configure storage class, install needed applications including casectl and cloudctl latest versions         
       casectl>1.6.1, cloudctl>3.4.2, podman/docker, skopeo>=1.0.0 

•	Install docker or podman      
           ` sudo yum check-update`    
            `sudo yum install docker`

•	Install skopeo     
           ` sudo yum install skopeo`

•	Install oc CLI in order to interact with OCP cluster      

•	Install cloudctl from https://github.com/IBM/cloud-pak-cli/releases      
           ` git clone https://github.ibm.com/IBMPrivateCloud/cloud-pak-airgap-cli.git`  
      
•	Setup environment variables      
	   `export BASTION_MACHINE=< your ip address >`    
       	   `export LOCAL_DOCKER_REGISTRY=${BASTION_MACHINE}:5000`    
	   `export CASE_ARCHIVE= ibm-cp-common-services `     
	   `export CASE_INVENTORY_SETUP= ibmCommonServiceOperatorSetup `    
	   `export LOCAL_DOCKER_USER=admin`     
	   `export LOCAL_DOCKER_PASSWORD=admin`     
 	   `export NAMESPACE=common-services`    
	   `export CASECTL_RESOLVE_IMAGES_MODE=pipelineline`    
 
1.	download case bundle and extract
       from https://github.ibm.com/IBMPrivateCloud/cloud-pak/blob/master/repo/case/ibm-cp-common-services

2.	setup local registry    
          `cd ibm-cp-common-services/inventory/ibmCommonServiceOperatorSetup/files`      
         ` ./airgap.sh registry service init -u admin -p admin -r ${BASTION_MACHINE}`      
          `./airgap.sh registry service start`    

3.	download component cases     
         ` casectl check items --downloadDir ./offline -c ./ibm-cp-common-services -i '*' --resourceLocation resolvers.yaml --resourceAuthLocation resolvers_auth.yaml –force`       

4.	configure deployment credentials and update cluster           
      cluster nodes will reboot, image content source policy is created         
	
	`cloudctl case launch --case $HOME/${CASE_ARCHIVE} --inventory ${CASE_INVENTORY_SETUP} --action configure-creds-airgap --namespace ${NAMESPACE} --args "--registry ${LOCAL_DOCKER_REGISTRY} --user ${LOCAL_DOCKER_USER} --pass ${LOCAL_DOCKER_PASSWORD}" -t 1`     

`cloudctl case launch --case $HOME/${CASE_ARCHIVE} --inventory ${CASE_INVENTORY_SETUP} --action configure-cluster-airgap --namespace ${NAMESPACE} --args "--registry ${LOCAL_DOCKER_REGISTRY} --user ${LOCAL_DOCKER_USER} --pass ${LOCAL_DOCKER_PASSWORD}  --inputDir $HOME/offline" -t 1`     


5.	Troubleshooting for OCP 4.4 and above      
    If you found the catalog source is not install successul. Please try following.     
		`oc get jobs --all-namespaces`     
		`openshift-marketplace               1883affac5356f0d11742cc32ab377820c2339fbb23edc11cdd70c7008089a3   0/1           72m        72m`   
		`openshift-marketplace               20d41ccd2f024cadd83483ff4a7651eb4c70dfc7b5ed14a30f87d5aab647b9a   0/1           73m        73m`    
		`openshift-marketplace               6efb36ef96bfa34fd69c703159cdcbd4ffd112563904af46a54f2a734db0ea8   0/1           72m        72m`   
		`openshift-marketplace               c4a9df27537ec906e3af8a6299a7e47095f881d1b26126394726c9d3dba5904   0/1           72m     `     

		oc get pods -n openshift-marketplace

		NAME                                                              READY   STATUS                  RESTARTS   AGE
		1883affac5356f0d11742cc32ab377820c2339fbb23edc11cdd70c70082f8jp   0/1     Init:ImagePullBackOff   0          74m
		20d41ccd2f024cadd83483ff4a7651eb4c70dfc7b5ed14a30f87d5aab6gpm5h   0/1     Init:ImagePullBackOff   0          75m
		6efb36ef96bfa34fd69c703159cdcbd4ffd112563904af46a54f2a734d4z5bk   0/1     Init:ImagePullBackOff   0          74m
		c4a9df27537ec906e3af8a6299a7e47095f881d1b26126394726c9d3db4wzx7   0/1     Init:ImagePullBackOff   0          74m

       If you found some openshift-marketplace jobs and related pods are not startup. Then need to manually mirror the images into your local registry and apply the imageContentSourcePolicy indicated after the image mirroring.
Run the following command to find your OCP release info

		oc adm release info

		Name:      4.6.0-rc.3
		Digest:    sha256:1040de7a859690dc2b7b7d91f05079071db1bfb9fba9474709f106ff402406ab
		Created:   2020-10-13T02:03:11Z
		OS/Arch:   linux/amd64
		Manifests: 444

		Pull From: quay.io/openshift-release-dev/ocp-release@sha256:1040de7a859690dc2b7b7d91f05079071db1bfb9fba9474709f106ff402406ab


Mirrorring the ocp-release image

		oc adm -a ./pullsecret release mirror --from=quay.io/openshift-release-dev/ocp-release@sha256:1040de7a859690dc2b7b7d91f05079071db1bfb9fba9474709f106ff402406ab --to=${BASTION_MACHINE}:5000/ibmcom --insecure

		.
		.
		.

		spec:
		  repositoryDigestMirrors:
		  - mirrors:
			- ${BASTION_MACHINE}:5000/ibmcom
			source: quay.io/openshift-release-dev/ocp-release
		  - mirrors:
			- ${BASTION_MACHINE}:5000/ibmcom
			source: quay.io/openshift-release-dev/ocp-v4.0-art-dev

      Creating a pull-secret, fixes all the issues related to ‘openshift-marketplace’

6.	mirroring images to local registry    

`		cloudctl case launch --case $HOME/${CASE_ARCHIVE} --inventory ${CASE_INVENTORY_SETUP} --action mirror-images --namespace ${NAMESPACE} --args "--registry ${LOCAL_DOCKER_REGISTRY} --user ${LOCAL_DOCKER_USER} --pass ${LOCAL_DOCKER_PASSWORD}  --inputDir $HOME/offline" -t 1`    


7.	configure cluster if local registry insecure and wait, replace with actual ip and port     
            `   oc patch image.config.openshift.io/cluster --type=merge -p '{"spec":{"registrySources":{"insecureRegistries":["IP-ADDRESS-OF-REGISTRY:PORT"]}}}'`     

8.	simulate disconnected environment by modifying worker routes     
	* delete default gateway     
*         add a fake default gateway to avoid dhcp refresh        

           route del default
               route add default gw ip-of-inf
-node

9.	deploy catalog      
	`	cloudctl case launch --case $HOME/${CASE_ARCHIVE} --inventory ${CASE_INVENTORY_SETUP} --action install-catalog  --namespace ${NAMESPACE} --args "--registry ${LOCAL_DOCKER_REGISTRY} --user ${LOCAL_DOCKER_USER} --pass ${LOCAL_DOCKER_PASSWORD}  --inputDir $HOME/offline" -t 1`     

     using $LOCAL_DOCKER_USER /$LOCAL_DOCKER_PASSWORD as admin/admin leads to the automatic installation of pods with no explicit mirroring required.    

10.	deploy operator     

     `          cloudctl case launch --case $HOME/${CASE_ARCHIVE} --inventory ${CASE_INVENTORY_SETUP} --action install-operator  --namespace ${NAMESPACE} --args "--registry ${LOCAL_DOCKER_REGISTRY} --user ${LOCAL_DOCKER_USER} --pass ${LOCAL_DOCKER_PASSWORD}  --inputDir $HOME/offline" -t 1`     


#brief regular deployment    

Installing cloudctl     

https://www.ibm.com/support/knowledgecenter/en/SSBS6K_3.2.x/manage_cluster/install_cli.html     

Install Common services in air-gapped env     

https://github.ibm.com/dingqq/case-air-gap/blob/master/README.md     
IBM/cloud-pak-cli    
https://github.com/IBM/cloud-pak-cli/releases    


internal validating CASE bundle airgap    
#Qian's doc     

https://pages.github.ibm.com/ICP-DevOps/cicd-docs/common_services/case_internal_validation.html   
   
Local registry make sure you added a correct entry in pull secret    

