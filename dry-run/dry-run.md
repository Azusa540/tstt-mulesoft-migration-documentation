# Dry-run restore of e-sl-adapter-api

Run on 23 Dec 2026. The test does not use Anypoint. The application is `e-sl-adapter-api` because it needs `mule.key`, a keystore, and secure properties.

## Runtime

| Item | Value |
|---|---|
| Java | Eclipse Temurin 11.0.33.1 |
| Mule | EE 4.4.0-20240821, build b731c8e0 |
| Licence | Evaluation, expiration 22 Jan 2027 |
| `MULE_HOME` | `C:\MuleSoft\mule-enterprise-standalone-4.4.0-20240821` |
| Deployable | `apps/e-sl-adapter-api/app_17304097_artifact.zip` copied as `apps/e-sl-adapter-api.jar` |
| SHA-1 | `bbed8e250ce5855e5342544b6b5cfcd970a6a697` |
| `mule.env` | `uat1` |
| Listener bind | `tstt.esb.hostname.server=0.0.0.0` and `secure::tstt.esb.hostname.server=0.0.0.0` |
| `mule.key` | not set. The original Blowfish key was not captured |

The recorded production runtime is 4.4.0-20230724. That patch is not on the public MuleSoft EE standalone repository. The public 4.4 EE zip available on 23 Dec 2026 is 4.4.0-20240821. The dry-run used that zip.

The unpacked application contains `ampliasvr.jks` at `${mule.home}/apps/e-sl-adapter-api/ampliasvr.jks`.

## Result

Mule started. Domain `default` deployed. Application `e-sl-adapter-api` status was `FAILED`.

The startup error is:

```
Couldn't find configuration property value for key ${mule.key}
```

The five listeners did not bind. `curl` to 9083, 9092, 9081, 8061, and 8062 failed with connection refused.

The backup jar, the UAT1 YAML, the keystore, Java 11, and a Mule EE 4.4 evaluation runtime are present. The five listeners come up only after the original `mule.key` is set. That value is still required. It is not in this package.

## Evidence

| File | Content |
|---|---|
| `dry-run/mule-console.txt` | Wrapper console, licence, deploy failure, application status FAILED |
| `dry-run/mule_ee.log` | Runtime log |
| `dry-run/e-sl-adapter-api.log` | Application log with the `${mule.key}` error |
| `dry-run/curl.txt` | Listener and curl results |
