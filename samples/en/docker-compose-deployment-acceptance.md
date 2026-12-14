# Verify a Docker Compose deployment before acceptance

<!-- TDS-GITHUB-EN-001 / COMPOSE · Author: Codex (ECHO) · Document owner: TDS operator -->

**Audience** Deployment operators familiar with Linux and Docker Compose.  
**Goal** Confirm that the service is responding with the approved release at startup, after restart, and after recovery.  
**Sample revision** EN v0.2 · 2026-12-13. Adapted from the Polish TDS-PILOT-002 B-R1 runbook. Historical measurements come from execution B.  
**Reference environment** An isolated Debian 13.8 amd64 VM, Docker Engine 29.10.1, and Compose 5.8.1. The simulated pilot covered one static service on `127.0.0.1:8080`.

The procedure below is an operator excerpt for reviewing the acceptance decision. The original lab used a dedicated fixture and an HTTP verification helper. Apply the checks with the Compose files, endpoint, expected response, and recovery configuration approved for your own environment.

## 1. Confirm the starting conditions

From the authorized test host, identify the Compose project, service, effective configuration, expected image or build, and endpoint. Confirm that the designated port and project resources are in the expected initial state. Record the approved configuration to use for recovery and verify the source of the expected response.

For the pilot, the approved response was the exact static HTML for release `TDS-240`. The HTML contained the heading `Tablica odbiorów` and the visible release marker `Wydanie demonstracyjne: TDS-240`. The controlled wrong-release variant was `TDS-239`.

**Stop before startup** if the image, project, port, configuration, or approved reference differs. Record the mismatch and ask the deployment owner to resolve it.

## 2. Start the service and check the response

Start the approved configuration. Confirm that exactly one container for the pilot service is running. From inside the test environment, issue a direct GET without following redirects. Check for HTTP 200 and compare the response body with the approved artifact.

The shell excerpt below illustrates the HTTP and body checks for the pilot's static page. Start in a private writable working directory and set `TDS_EXPECTED_HTML` to the absolute path of a verified reference HTML file for the approved release. It writes the received body to a new file in the working directory.

```bash
(
  set -euo pipefail
  : "${TDS_EXPECTED_HTML:?Set the path to the approved release HTML file}"
  test -r "$TDS_EXPECTED_HTML"
  response=$(mktemp ./tds-response.XXXXXX)
  printf 'Response file: %s\n' "$response"
  status=$(curl --silent --show-error --max-time 2 \
    --output "$response" --write-out '%{http_code}' \
    http://127.0.0.1:8080/)
  printf 'HTTP status: %s\n' "$status"
  if [ "$status" != 200 ] || ! cmp -s -- "$TDS_EXPECTED_HTML" "$response"; then
    printf 'STOP: HTTP status or response body differs from the approved release.\n' >&2
    exit 1
  fi
  printf 'PASS: HTTP 200 and approved response body.\n'
)
```

**Acceptance criteria** The service count, HTTP code, and content all match the agreed results. For a service with dynamic HTML or JSON, define stable response fields and an approved release identifier before testing. The byte comparison above is for a static artifact.

## 3. Restart, check the stop condition, and verify recovery

1. **Restart the same service.** Measure elapsed time from the start of the restart. In the pilot, the approved response had to return within 60 seconds. A timeout, failed restart, or HTTP 200 with unexpected content stops acceptance.
2. **Check the wrong-release case in an approved simulation.** The pilot deliberately served `TDS-239` under the same service and URL. The expected decision was to reject the deployment even though HTTP returned 200. This is a passing negative test and a failed service acceptance.
3. **Reapply the approved baseline and verify the service.** Check that one correct container is running, the wrong variant is inactive, and the original endpoint again returns HTTP 200 with the approved body. Capture that result before stopping or cleaning up the test project.

## Record the decision

| Check | Expected in the pilot | Recorded outcome |
| --- | --- | --- |
| Startup | HTTP 200 and approved `TDS-240` content | Matched |
| Restart | Approved content within 60 seconds | Matched after 10.797 seconds |
| Wrong-release simulation | HTTP 200 with `TDS-239` must stop acceptance | Deployment rejected |
| Recovery | Approved `TDS-240` content restored at the same endpoint | Matched before cleanup |

On STOP, record the environment and agreed release, the check that failed, expected and observed results, elapsed time when relevant, and a link to the sanitized evidence. Keep acceptance open until the approved baseline and its checks pass. Clean up only the resources owned by the test project after preserving the evidence.

**Validation scope** These are prior results from an internal simulation of one static HTTP service on a VM loopback interface. The portable shell excerpt is an English adaptation of the decision criteria, separate from the original measurement helper.

[TDS case study and validation summary (Polish)](https://github.com/echozeroops/technical-documentation-studio/blob/b8a174f90dd084ff29ef2bb35ec6c420225cbba9/case-studies/tablica-odbiorow.md)

[Back to the English portfolio](../../README.en.md)
