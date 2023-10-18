
# Onboarding to GCP
## Full Automation
- All up: bootstrap project creation, GKE cluster creation, LZ packages deployment
- All down: (more of a developer workflow)
## New GCP Organization

## Developer Configuration
- see https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues/559
### Google Cloud Shell
- development environment out of the box.  http://shell.cloud.google.com/ Note the 180 day file system reset (log in at least once per H1/H2) and the 50 hour/week quota - 
### Local Development - Containerized
We have a containerized Dockerfile dev environment referenced in gcp-tools https://github.com/ssc-spc-ccoe-cei/gcp-tools/tree/main/devcontainer
### Local Development - Manual
- see https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues/559

#### Use ADC credentials via SA
https://cloud.google.com/docs/authentication/client-libraries
https://cloud.google.com/docs/authentication/client-libraries#java

set maven 
https://cloud.google.com/storage/docs/reference/libraries

add to pom.xml as usual
```
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>com.google.cloud</groupId>
      <artifactId>libraries-bom</artifactId>
      <version>26.24.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>com.google.cloud</groupId>
    <artifactId>google-cloud-storage</artifactId>
  </dependency>
```

#### Run a GCP GCS example

http://localhost:8080/nbi/swagger-ui.html#/application-service-controller

<img width="1690" alt="Screenshot 2023-10-16 at 12 58 26" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/eb340723-2417-46ba-a73e-90e60a835ab7">
```

@Service
public class ApplicationService implements ApplicationServiceLocal {

	@Override
	public String health() {
		return "OK";
	}

	@Override
	public String gcp() {
		try {
			authenticateImplicitWithAdc("gen-ai-old");
		} catch (IOException io) {
			System.out.println(io.getMessage());
		}
		return "gcp";
	}
	
	// https://cloud.google.com/docs/authentication/client-libraries#java
	private void authenticateImplicitWithAdc(String project) throws IOException {

		    // *NOTE*: Replace the client created below with the client required for your application.
		    // Note that the credentials are not specified when constructing the client.
		    // Hence, the client library will look for credentials using ADC.
		    //
		    // Initialize client that will be used to send requests. This client only needs to be created
		    // once, and can be reused for multiple requests.
		    Storage storage = StorageOptions.newBuilder().setProjectId(project).build().getService();

		    System.out.println("Buckets:");
		    Page<Bucket> buckets = storage.list();
		    for (Bucket bucket : buckets.iterateAll()) {
		      System.out.println(bucket.toString());
		    }
		    System.out.println("Listed all storage buckets.");
		  }
	
	  
	@Override
	public String forward() {
		// TODO Auto-generated method stub
		return "OK";
	}
}


2023-10-16 12:46:34.327 DEBUG 61449 --- [nio-8080-exec-8] o.s.web.servlet.DispatcherServlet        : GET "/nbi/app/gcp", parameters={}
2023-10-16 12:46:34.328 DEBUG 61449 --- [nio-8080-exec-8] s.w.s.m.m.a.RequestMappingHandlerMapping : Mapped to global.packet.magellan.controller.ApplicationServiceController#getGCP()
Buckets:
Bucket{name=gen-ai-old}
Listed all storage buckets.
2023-10-16 12:46:34.992 DEBUG 61449 --- [nio-8080-exec-8] m.m.a.RequestResponseBodyMethodProcessor : Using 'text/plain', given [*/*] and supported [text/plain, */*, text/plain, */*, application/json, application/*+json, application/json, application/*+json, application/x-jackson-smile, application/cbor]
2023-10-16 12:46:34.992 DEBUG 61449 --- [nio-8080-exec-8] m.m.a.RequestResponseBodyMethodProcessor : Writing ["gcp"]
2023-10-16 12:46:34.993 DEBUG 61449 --- [nio-8080-exec-8] o.s.web.servlet.DispatcherServlet        : Completed 200 OK
2023-10-16 12:46:35.013 DEBUG 61449 --- [nio-8080-exec-4] o.s.web.servlet.DispatcherServlet        : GET "/nbi/webjars/springfox-swagger-ui/fonts/titillium-web-v6-latin-600.woff2", parameters={}
2023-10-16 12:46:35.014 DEBUG 61449 --- [nio-8080-exec-4] o.s.w.s.handler.SimpleUrlHandlerMapping  : Mapped to ResourceHttpRequestHandler ["classpath:/META-INF/resources/webjars/"]
2023-10-16 12:46:35.016 DEBUG 61449 --- [nio-8080-exec-4] o.s.web.servlet.DispatcherServlet        : Completed 200 OK

```

Working ADC GCP for GCS example from above
https://github.com/obrienlabs/magellan/commit/554164ff0fd09e59abcc174eaf5b834b75bd3579


#### Setup gcloud SDK
- https://cloud.google.com/sdk/docs/install

#### Local Development - CSP VM

##### Local GCP SDK docs - using a separate ubuntu VM on AWS
- create a VM (with ssh key)
- create EIP
- associate EIP
- ssh from local laptop

```
michaelobrien@mbp7 gcp-tools % dig bastion.obrienlabs.cloud
bastion.obrienlabs.cloud. 212	IN	A	54.167.180.91
michaelobrien@mbp7 gcp-tools % ssh ubuntu@bastion.obrienlabs.cloud
```
follow the linux (not the debian/ubuntu) version - even for ubuntu (via curl/tar)
https://cloud.google.com/sdk/docs/install#linux

Install the gcloud CLI
```
curl -O https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-cli-450.0.0-linux-x86_64.tar.gz
# will take about a min
tar -xf google-cloud-cli-450.0.0-linux-x86_64.tar.gz

ubuntu@ip-172-31-46-142:~$ ./google-cloud-sdk/install.sh
Welcome to the Google Cloud CLI!
Your current Google Cloud CLI version is: 450.0.0
The latest available version is: 450.0.0
ubuntu@ip-172-31-46-142:~$ source ~/.bashrc
ubuntu@ip-172-31-46-142:~$ gcloud version
Google Cloud SDK 450.0.0
bq 2.0.98
bundled-python3-unix 3.9.16
core 2023.10.06
gcloud-crc32c 1.0.0
gsutil 5.26

$ gcloud components update

```
## Google API Calls
### Local to GCP API calls over public IPs

#### Get Authorization Token
- https://cloud.google.com/bigquery/docs/authorization
- https://cloud.google.com/docs/authentication/provide-credentials-adc#how-to
- https://github.com/GoogleCloudPlatform/shell-samples/blob/HEAD/bigquery/authorization/snippets.sh
```
gcloud auth application-default login
```
after we work with
```
gcloud auth application-default print-access-token
ACCESS_TOKEN="$(gcloud auth application-default print-access-token)"
```
create a default big query table - in this case one of my GPS data exports
[201611185_gps_distinct_rollerblad.csv](https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/files/12587461/201611185_gps_distinct_rollerblad.csv)
<img width="1823" alt="Screenshot 2023-09-12 at 10 18 49" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/24765473/24a13d31-82e3-44df-b733-cd301a356216">

```
biometric:benchmark michaelobrien$ export GOOGLE_CLOUD_PROJECT=bigquery-ol

biometric:benchmark michaelobrien$ curl -H "Authorization: Bearer $ACCESS_TOKEN" \
>   "https://www.googleapis.com/bigquery/v2/projects/$GOOGLE_CLOUD_PROJECT/datasets"
{
  "kind": "bigquery#datasetList",
  "etag": "irRvAdMvQcDWywbnuMPyBg==",
  "datasets": [
    {
      "kind": "bigquery#dataset",
      "id": "bigquery-ol:rollerblade",
      "datasetReference": {
        "datasetId": "rollerblade",
        "projectId": "bigquery-ol"
      },
      "location": "northamerica-northeast1"
    }
  ]
}
curl -H "Authorization: Bearer $ACCESS_TOKEN"  https://bigquery.googleapis.com/bigquery/v2/projects/bigquery-ol/datasets/rollerblade
{
  "kind": "bigquery#dataset",
  "etag": "YGr4j2cVE8o77F0DFWySFg==",
  "id": "bigquery-ol:rollerblade",
  "selfLink": "https://bigquery.googleapis.com/bigquery/v2/projects/bigquery-ol/datasets/rollerblade",
  "datasetReference": {
    "datasetId": "rollerblade",
    "projectId": "bigquery-ol"
  },
  ...
}

biometric:benchmark michaelobrien$ curl -H "Authorization: Bearer $ACCESS_TOKEN"  https://bigquery.googleapis.com/bigquery/v2/projects/bigquery-ol/datasets/rollerblade/tables/rollerblade/data?maxResults=2
{
  "kind": "bigquery#tableDataList",
  "etag": "wVKEep3xEdb51S3g1w7o3w==",
  "totalRows": "4331",
  "pageToken": "BHGUBPMJRIAQAAASAUIIBAEAAUNAICACCABCB77777777777757SUACKQAAQUSYKCYFAWYTJM5YXKZLSPEWW63ARQX7PZB65AAAAAEQLOJXWY3DFOJRGYYLEMUNCINLEHE2GIYTEHEWWMMJUMUWTIM3GMQWTQZJQMYWTEMJVGFRWEOJTME3DMMQSBNZG63DMMVZGE3DBMRSRUJBYG5RTQNZUGM3S2YZZGBSC2NBWGVTC2OJYGA4C2ZJXGY4WGMBTGRSGEMLE",
  "rows": [
    {
      "f": [
        {
          "v": "45.424712"
        },
        {
          "v": "-75.698209"
```


### Local to GCP API calls over private IPs in a PSC (Private Service Connect) Configuration
- https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues/494#issuecomment-1715822826

### GCP SDK Developer Guide
- see https://github.com/cloud-quickstart/gcp-landing-zone#authenticate
- Refer to https://cloud.google.com/java/docs/reference
- https://cloud.google.com/storage/docs/reference/libraries#client-libraries-install-java
- https://github.com/googleapis/google-cloud-java

# Setup/Deployment
## 1 - Bootstrap Project
## 2 - KCC GKE Cluster Deployment
## 3 - KCC LZ V2 Package Deployments

# Deletion/Teardown
## Deleting an individual GCP service
## Deleting KCC Packages
## Deleting the KCC GKE cluster
## Stopping/Restarting the KCC GKE cluster
# Workarounds/Triage
# Developer / DevOps Throughput

## Developer Configuration - Relaxed Constraints
The landing zone comes up with near production level constraints - it helps to turn off most of these during development.

### Organization Policy Overrides
Ref: https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues/550

Organization policies like the resource location restriction **constraints/gcp.resourceLocations** in https://console.cloud.google.com/iam-admin/orgpolicies/gcp-resourceLocations needs an override at the org, folder or project level if you are experimenting with resource in other regions.

The following kcc based services account has write access to organization policies
```
policies-sa@kcc-kls-cluster3.iam.gserviceaccount.com
policies-sa
Organization Policy Administrator
```
However if you wish to have more than list rights on your own user identity account add the following role to your user.
**roles/orgpolicy.policyAdmin**

Before....

<img width="994" alt="Screenshot 2023-10-12 at 2 18 33 PM" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/94715080/6f2804ed-385d-4cfc-8ccb-5ad8714dbb3c">

#### GCloud
```
gcloud projects add-iam-policy-binding $PROJECT_ID --member=user:$USER_EMAIL --role=roles/orgpolicy.policyAdmin
or
gcloud organizations add-iam-policy-binding $ORG_ID --member=user:$USER_EMAIL --role=roles/orgpolicy.policyAdmin
```
#### Console
<img width="524" alt="Screenshot 2023-10-12 at 2 18 17 PM" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/94715080/322655cf-b115-466f-9767-0cb8a7fcb194">

<img width="799" alt="Screenshot 2023-10-12 at 2 20 02 PM" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/94715080/54053cc6-ddd7-4590-909b-ff62c296565f">


# Workflow Examples
## Developer Workflows
# Links