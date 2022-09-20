The setup for Natural Language API usage is not necessarily intuitive. To use the natural language API, the following must be done:
* [Create a Google Cloud Project](https://cloud.google.com/resource-manager/docs/creating-managing-projects#console)
* [Install the Google Cloud CLI](https://cloud.google.com/sdk/docs/install)
* In the Google Cloud CLI, enter
`gcloud auth application-default login`
and log in to authenticate and create the appropriate credentials
* [Add the Natural Language API to the project](https://console.cloud.google.com/apis/library/language.googleapis.com?project=softwareminiproject)
* Add credentials to project by entering
`gcloud auth application-default set-quota-project <projectID>` into the Cloud CLI

