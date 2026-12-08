# ClamAV Helm Chart

This helm chart installs the following kubernetes resources:

***Service***: provides the main entry point for applications to access the `clamd` daemon, e.g. _tcp://clamav:3310_

***Deployment***: runs `clamd` using an image that includes an up-to-date antivirus database. ClamD configuration is mounted from a ConfigMap.

***CronJob***: The job re-deploys the above deployment on the schedule specified.  This pulls the latest image, which includes an up-to-date antivirus database. Note: requires service account with necessary permissions to restart. The ClamAV image repo is here: <https://github.com/ministryofjustice/hmpps-utility-container-images>

## Issues

Freshclam has been removed from this chart due to problems with rate limiting on the official ClamAV database. The increased number of ClamAV instances in the CP cluster caused the official database.clamav.net service to enforce strict HTTP rate limits. The image is instead built with a fresh up-to-date ClamAV database and the deployment restarts daily so it pulls the latest image via the CronJob.

## Checking if the AV DB is up-to-date

The normal way for `freshclam` to get it's updates is to query a DNS txt record, e.g.

```bash
$ host -t txt current.cvd.clamav.net;
current.cvd.clamav.net descriptive text "0.102.1:59:25680:1577795340:1:63:49191:331"
```

...from the output here we can see that `25680` is the latest version of the daily.cvd database that is available. 

This should be checked against the running version, which can be done like this:

```bash
kubectl -n [namespace] exec -it clamav-7b9b698c77-cd9xh -c clamd -- clamd --version
```

### Setup

A service account must be created in order to use this chart. There are two options to achieve this:
1. create a PR in cloud platform environments adding [this file](https://github.com/ministryofjustice/cloud-platform-environments/blob/main/namespaces/live.cloud-platform.service.justice.gov.uk/hmpps-document-management-dev/resources/serviceaccount-refreshclamav.tf) to the namespace.
2. The circleci service account in the namespace must have the permissions to handle reading/writing serviceaccounts and set the `createServiceAccount` value to true in the helm deploy

Installation:

```bash
helm --namespace [namespace] install clamav ./clamav --values=values.yaml
```

Upgrade:

```bash
helm --namespace [namespace] upgrade clamav ./clamav --values=values.yaml
```

### ClamD configuration

The scan limits in `clamd.conf` can be overridden in the chart values:

```yaml
clamd:
  maxScanSize: 400M
  maxFileSize: 260M
  maxFiles: 10000
  streamMaxLength: 260M
```

These are the defaults. Size values accept ClamAV's size suffixes, such as `M` or `K`.

Manually test cronjob refresh of data:

```bash
kubectl -n [namespace] create job testingrefresh --from=cronjob/clamav
```
