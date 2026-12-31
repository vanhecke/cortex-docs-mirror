# Troubleshooting
> Resolve unexpected build results from the Jenkins plugin.
Applies to: APPSEC
Other versions: APPSEC `../../../../application-security-posture-management-aspm/manage-the-third-party-data-lifecycle/manage-dynamic-application-testing-dast-issues/troubleshooting.md`; APPSEC `../../../../application-security-posture-management-aspm/unified-application-security-policies/appsec-policy-exceptions/troubleshooting.md`; APPSEC `../../../../code-security/ide/visual-studio/troubleshooting.md`; APPSEC `../../ingest-third-party-data-sources/generic-3rd-party-appsec-collector/troubleshooting.md`; CLOUD-PM CLOUD-RT APPSEC `../../../../code-to-cloud/code-to-cloud/troubleshooting.md`
src: application-security/application-security/onboard-data-sources/integrate-ci-tools/jenkins-plugin-for-ci-image-scans/troubleshooting

**The build fails with a severity threshold message but the Cortex Cloud console shows the image as passing.**

The severity gate is evaluated by the plugin against finding severity, independently of the tenant verdict. A tenant policy that does not block the finding does not suppress the severity gate. Either raise Fail build on severity, or set Fail build on severity to None and rely on the tenant verdict.

**The build fails reporting that the threshold could not be evaluated.**

A severity threshold is set, but the scan returned no machine-readable findings. This is the fail-closed path. Select Debug logging in the Cortex Cloud section and re-run the build to capture the scan output, then confirm the scan completed. To allow the build to proceed on exit-code-only gating, clear Fail build if results can't be parsed.

**Test Connection fails.**

Confirm the API base URL uses HTTPS and points to a public tenant address. Confirm the API key is active in the Cortex Cloud console and the API key ID matches the API key. Test Connection reports the underlying failure reason after Connection failed:.

**The scan cannot read the image.**

Confirm the image exists on the agent that runs the build, and that the Docker daemon is reachable from that agent. When the Docker daemon listens on a non-default socket, set Docker host on the build step.

**Builds on the same agent are slow to start the first scan.**

The first build on an agent downloads and caches the Cortex Unified CLI. Concurrent builds on one agent wait for a single download rather than downloading in parallel, then reuse the cached binary. If the download takes longer than 180 seconds, the waiting builds fail with Timed out after 180s waiting to provision the Cortex CLI; re-run them once the download completes. A build that is interrupted during the download can leave its lock behind, so later builds time out even though no download is running. The plugin clears a lock older than five minutes, so re-run the build once five minutes have passed since the interrupted build. To avoid the download entirely, pre-install the Cortex Unified CLI on the agent and set CLI path (optional).

The build agent requires outbound HTTPS access to the tenant, which is separate from the controller access that Test Connection exercises. Test Connection runs on the controller and passing Test Connection does not prove the agent has network access.

On an agent behind an egress proxy or without outbound access, pre-install the Cortex Unified CLI on the agent and set CLI path (optional) to the absolute path of the binary. Setting CLI path (optional) removes the download from the build path entirely.

**The build fails reporting that the Cortex Unified CLI cannot be integrity-verified.**

The plugin refuses to execute a downloaded binary that it cannot verify against the checksum the tenant supplies. The refusal is deliberate and fails closed, because the plugin executes the binary on the build agent. Re-run the build to retry the download. If the failure repeats, pre-install a Cortex Unified CLI binary obtained through a trusted channel and set CLI path (optional), and raise the checksum failure with Palo Alto Networks support.

**Test Connection passes but the build fails to authenticate.**

Test Connection validates the credentials from the Jenkins controller. A build runs on an agent, so a scan can still fail when the agent reaches a different network path to the tenant, or when the API key is revoked or expires between configuration and the build. Confirm the API key is still active in the Cortex Cloud console, then select Debug logging in the Cortex Cloud section and re-run the build to capture the authentication failure in the build log. Credentials are masked in the build log, so the log is safe to share.
