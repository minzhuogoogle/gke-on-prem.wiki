# Summary
The script gke_onprem_test is an Anthos-Ready verification tool for GKE On-Prem
deployment for Google Cloud Platform Partner.

# Functions tested in the script
* Verify an admin/user GKE On-Prem Cluster can be created using yaml file using DHCP.
* Verify an admin/user GKE On-Prem Cluster can be created using yaml file static ip.
* Verify an addition user cluster can be created using DHCP.
* Verify an addition user cluster can be created using static IP.
* Verify user cluster can be deleted.
* Verify cluster health state.
* Verify size of nodes for cluster can be changed.
* Verify service can be deployed in user cluster.
* Verify replica for deployed service can be changed.
* Verify service is accessible via VIP.
* Verify user specified load test for deployed service.
* Verify service can be removed in user cluster.

Script can upload test log file to user defined GCS bucket using user defined service account authorization.



Prerequisite
Requirement for work station where script is going to run.
1. Workstation should have kubectl installed.
2. Workstation should have gkectl installed.
3. Workstation should have python installed.
4. Workstation should have ip access to server's ip for both admin and user
   cluster.
5. If desired testlog can be uploaded to Google Cloud Storage bucket.
   Scripe can load service account to have it authenticated for GCS bucket.
6. Script requires admin cluster kubecfg file and user cluster kubecfg file,
   which should be provided by partner.
7. Script requires VIP for workload load-balancer testing.


# Where to get test script
test script: gke_onprem_test

Script can be downloaded from:
1. GCS Bucket gs://anthos_ready_test_script/
   Google Cloud SDK is required to be installed to access GCS bucket.
2. Github repo: https://github.com/minzhuogoogle/gke-on-prem
3. Executable python binary: gke_onprem_test
   Note: this script can be run on admin workstation installed using OVA for
   Anthos Release 1.0.10.
4. All can be downloaded from gcs bucket:
   gsutil ls gs://anthos_ready_test_script
   gs://anthos_ready_test_script/README
   gs://anthos_ready_test_script/admin.ip.yaml
   gs://anthos_ready_test_script/cpe-user-3.yaml
   gs://anthos_ready_test_script/gke_onprem_test.v1.0.1
   gs://anthos_ready_test_script/gke_onprem_test.v1.0.2
   gs://anthos_ready_test_script/gke_onprem_test_lowbw.py
   gs://anthos_ready_test_script/myplatform.cfg.txt
   gs://anthos_ready_test_script/sample.test.log
   gs://anthos_ready_test_script/user1.ip.yaml
   gs://anthos_ready_test_script/user2.ip.yaml
   gs://anthos_ready_test_script/user3.ip.yaml
   gs://anthos_ready_test_script/user4.ip.yaml


# How to run it
Before running the testing script copy admin and user cluster kubeconfig files to the same directory.

When running script provide path to admin and user cluster config files, admin cluster config file name, user cluster config file name and VIP for workload load-balancer.

usage:
ubuntu@admin-ga-3:~/anthos_ready_v1.0.2$ ./gke_onprem_test --help
usage: gke_onprem_test [-h] -cfgpath CLUSTERCFGPATH [-admin ADMCFG]
                       [-user USERCFG] -lbip LBSVCIP [-testlog ANTHOSTESTLOG]
                       [-gcs GCSBUCKET] [-serviceacct SERVICEACCT]
                       [-loop TESTLOOP] [-abort] [-partner PARTNER]
                       [-platformcfg PLATFORMCFGFILE] [-request TOTALREQ]
                       [-concurrent CONCURRENT] [-maxtime MAXTIME]
                       [-createcluster] [-createyamlfile CREATEYAMLFILE]
                       [-newusercluster] [-clusteryaml CLUSTERYAML]
                       [-userclustername USERCLUSTERNAME]
                       [-userpartition USERPARTITION]
                       [-controlplanevip CONTROLPLANEVIP]
                       [-staticipblock STATICIPBLOCK] [-ingressvip INGRESSVIP]
                       [-deleteusercluster] [-skipimageprepare]
                       [-saveusercluster]

optional arguments:
  -h, --help            show this help message and exit
  -cfgpath CLUSTERCFGPATH, --clustercfgpath CLUSTERCFGPATH
                        Absolute Path for cluster kubeconfig files
  -admin ADMCFG, --adminclustercfg ADMCFG
                        Admin Cluster kubeconfig file
  -user USERCFG, --userclustercfg USERCFG
                        User Cluster kubeconfig files
  -lbip LBSVCIP, --lbsvcip LBSVCIP
                        IP Address for Load-balancer for service to be
                        deployed
  -testlog ANTHOSTESTLOG, --testlog ANTHOSTESTLOG
                        Prefix for test log file
  -gcs GCSBUCKET, --gcsbucket GCSBUCKET
                        GCS bucket where file is to be uploaded to
  -serviceacct SERVICEACCT, --serviceacct SERVICEACCT
                        Google Cloud service account
  -loop TESTLOOP, --testloop TESTLOOP
                        number of loops test cases to be run
  -abort, --abortonfailure
                        flag to set whether to abort test if failure occures
  -partner PARTNER, --partner PARTNER
                        Anthos Partner
  -platformcfg PLATFORMCFGFILE, --platformcfgfile PLATFORMCFGFILE
                        Partner provided file for platform detail information
  -request TOTALREQ, --totalrequest TOTALREQ
                        Total Requests sent to the deployed service
  -concurrent CONCURRENT, --concurrent CONCURRENT
                        Number of concurrent sessions initialized with the
                        deployed service
  -maxtime MAXTIME, --maxtime MAXTIME
                        Maximum time required to finish all requests in second
  -createcluster, --createcluster
                        Flag whether to create a new GKE On-Prem cluster or
                        not, by default flag is set as False
  -createyamlfile CREATEYAMLFILE, --createyamlfile CREATEYAMLFILE
                        yaml file to create a new gke on-prem cluster
                        including admin and user cluster
  -newusercluster, --newusercluster
                        flag whether to create a new user cluster or not, by
                        default, flag is set to False
  -clusteryaml CLUSTERYAML, --clusteryaml CLUSTERYAML
                        Yaml file used to create the admin and the first user
                        cluster
  -userclustername USERCLUSTERNAME, --userclustername USERCLUSTERNAME
                        New User Cluster name
  -userpartition USERPARTITION, --userpartition USERPARTITION
                        Partition on BIGIP
  -controlplanevip CONTROLPLANEVIP, --controlplanevip CONTROLPLANEVIP
                        Control Plan VIP for new cluster
  -staticipblock STATICIPBLOCK, --staticipblock STATICIPBLOCK
                        Yaml file for static ip block
  -ingressvip INGRESSVIP, --ingressvip INGRESSVIP
                        Ingress VIP for new cluster
  -deleteusercluster, --deleteusercluster
                        flag to set whether to delete user cluser
  -skipimageprepare, --skipimageprepare
                        flag to skip image preparation
  -saveusercluster, --saveusercluster
                        flag to save user cluster created by the script


Sample script run command:
1. Run Test and abort test if test fails in the user cluster
./gke_onprem_test  -cfgpath /home/ubuntu/anthos_ready/kubecfg -admin kubeconfig.cpe.1
-user cpe-user-1-1-kubeconfig -lbip 100.115.253.112   --gcs gs://anthos_ready_test_log
-serviceacct /home/ubuntu/vsphere/release-reader-key.json
-platformcfg myplatform.cfg.txt -abort

2. Run Test and continue regardless whether test fails or not
./gke_onprem_test  -cfgpath /home/ubuntu/anthos_ready/kubecfg -admin kubeconfig.cpe.1
-user cpe-user-1-1-kubeconfig -lbip 100.115.253.112   --gcs gs://anthos_ready_test_log
-serviceacct /home/ubuntu/vsphere/release-reader-key.json
-platformcfg myplatform.cfg.txt

3. Run Test on multiple user clusters. User kube config files are divided by comma
./gke_onprem_test  -cfgpath /home/ubuntu/anthos_ready/kubecfg -admin kubeconfig.cpe.1
-user cpe-user-1,cpe-user-2 -lbip 100.115.253.112   --gcs gs://anthos_ready_test_log
-serviceacct /home/ubuntu/vsphere/release-reader-key.json
-platformcfg myplatform.cfg.txt

4. Run test for loop 100
./gke_onprem_test  -cfgpath /home/ubuntu/anthos_ready/kubecfg -admin kubeconfig.cpe.1
-user cpe-user-1-1-kubeconfig -lbip 100.115.253.112   --gcs gs://anthos_ready_test_log
-serviceacct /home/ubuntu/vsphere/release-reader-key.json
-platformcfg myplatform.cfg.txt  -loop 100

5. Create a new admin/user cluster and continue all tests.
./gke_onprem_test -cfgpath /home/ubuntu/anthos_ready/kubecfg   -lbip 100.115.253.154   -abort -partner  google  -createcluster -createyamlfile cpe-user-3.yaml -newusercluster -clusteryaml cpe-user-3.yaml -userclustername cpe-user-3-2 -userpartition cpe-user-3-2 -controlplanevip 100.115.253.143 -ingressvip 100.115.253.144 -staticipblock user2.ip.yaml 

6. Create a new admin/user cluster and the 2nd user cluster, and continue all tests for all users clusters. Upon test is done delete the 2nd user cluster.
./gke_onprem_test -cfgpath /home/ubuntu/anthos_ready/kubecfg   -lbip 100.115.253.154   -abort -partner  google  -createcluster -createyamlfile cpe-user-3.yaml -newusercluster -clusteryaml cpe-user-3.yaml -userclustername cpe-user-3-2 -userpartition cpe-user-3-2 -controlplanevip 100.115.253.143 -ingressvip 100.115.253.144 -staticipblock user2.ip.yaml 

7. Create a new user cluster and continue all tests for all users clusters. After test is done, delete user cluster "cpe-user-3-3"
./gke_onprem_test -cfgpath /home/ubuntu/anthos_ready/kubecfg   -lbip 100.115.253.154   -abort -partner  google  -admin kubeconfig -user cpe-user-3-1-kubeconfig -newusercluster -clusteryaml cpe-user-3.yaml -userclustername cpe-user-3-3 -userpartition cpe-user-3-3 -controlplanevip 100.115.253.145 -ingressvip 100.115.253.146 -staticipblock user3.ip.yaml 

8. Create a new user cluster and continue all tests for all users clusters. After test is done, keep user cluster "cpe-user-3-3"
./gke_onprem_test -cfgpath /home/ubuntu/anthos_ready/kubecfg   -lbip 100.115.253.154   -abort -partner  google  -admin kubeconfig -user cpe-user-3-1-kubeconfig -newusercluster -clusteryaml cpe-user-3.yaml -userclustername cpe-user-3-3 -userpartition cpe-user-3-3 -controlplanevip 100.115.253.145 -ingressvip 100.115.253.146 -staticipblock user3.ip.yaml -saveusercluster

9. Create a new admin/user cluster and continue all tests without running "gkectl prepare" before creating admin/user cluster.
./gke_onprem_test -cfgpath /home/ubuntu/anthos_ready/kubecfg   -lbip 100.115.253.154   -abort -partner  google  -createcluster -createyamlfile cpe-user-3.yaml -newusercluster -clusteryaml cpe-user-3.yaml -userclustername cpe-user-3-2 -userpartition cpe-user-3-2 -controlplanevip 100.115.253.143 -ingressvip 100.115.253.144 -staticipblock user2.ip.yaml --skipimageprepare

10. Run test with user defined traffic pattern: total 1000 request using 10 concurrent sessions, expect all requests to be done within 60 seconds.
./gke_onprem_test  -cfgpath /home/ubuntu/anthos_ready/kubecfg -admin kubeconfig.cpe.1
-user cpe-user-1,cpe-user-2 -lbip 100.115.253.112   --gcs gs://anthos_ready_test_log
-serviceacct /home/ubuntu/vsphere/release-reader-key.json
-platformcfg myplatform.cfg.txt -request 1000 -concurrent 10 -maxtime 60


# Version History
## V1.0.1  June 2019
* script can run gkectl diag check.
* script can resize user cluster
* script can apply workload and run sanity check for workload.
* script can modify replica for workload.
* script can run sanity traffic test for workload.
* script can cleanup workload.
* script can run all tests N times in the loop per user's request.
* script can continue or abort test upon test failure per user's request.

## V1.0.2  July 2019
* script can create a new GKE OnPrem Admin/User Cluster if yaml creation file is provided.
* script can create addition GKE OnPrem User Cluster. 
* script supports static ip in addition to DHCP which is by default in V1.0.1.If static ip is used, for initial admin/user cluster and each additional user cluster a yaml file which contains ip block should be supplied. 
* script supports feature to delete any user cluster.
* script support feature to clean up newly created user cluster by default. This can be skipped if "-savecluster" is set.  
             

# FAQ


# Contact
anthos-platform-ready@google.com
