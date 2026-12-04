# Changes to AMAZON2027-CIS

## Beta 0.0.1 - Amazon Linux 2027, based on CIS Amazon Linux 2023 Benchmark v2.0.0
## December 2026 - QA fixes

- ci: PR pipelines triggered by pull_request, not pull_request_target; fork and Dependabot PRs skipped
- ci: first-interaction welcome job removed
- ci: PR pipelines merged into lockdown_workflow.yml
- ci: each run publishes its result as a pipeline badge
- ci: test instance destroyed unless debug is enabled
- ci: Dependabot update target set to the 0.0.1 benchmark line
- README: pipeline badges read the published results
- README: rendered from the canonical template; benchmark version badges read the role defaults

## November 2026 - QA fixes

- GitHub workflows added, actions pinned with actions.lock and dependabot
- mount option handlers keep the fstab source, type, dump and passno
- auditd immutable state read from the kernel
- grub regeneration handler no longer swallows failures
- chronyd restarted on change when it is running, stale ntp-pool.sources link removed first
- Restart rsyslog and Restart firewalld skipped in check mode when not installed
- Reload sysctl skipped in containers
- prelim: interactive user names anchored, crypto policy discovery on every tag, sshd file touch idempotent
- tmp.mount: nodev and nosuid always kept
- journald keep-free defaults 500M and 50M
- audit bridge: sshd allow and deny lists and banner quoted, sshd_config_file and dotperm passed
- 1.1.1.x, 3.2.x: modules in use set the reboot flag, install lines /bin/false
- 1.1.1.5: discovery script skipped in check mode when not copied
- 1.2.1.3: gpg key update moved out of prelim
- 1.3.1.x: relabel scheduled and reboot flagged when SELinux was disabled
- 1.6.x: crypto policy reapplied when the module is missing from the active policy
- 2.1.x: service masks skipped in containers; 2.1.16: nginx-plus removed
- 2.1.21: listening services from ss
- 2.3.x: chronyd restarted on change
- 2.4.1.1, 2.4.1.2: skipped without cronie
- 3.3.x: conflicting sysctl entries commented out
- 3.3.2.x: IPv6 settings written whenever the kernel has IPv6
- 4.1.x: skipped with a warning when firewalld is not installed or running
- 4.1.3: sshd ports opened in the default zone
- 4.1.9: firewalld restarted when nftables was running
- 5.1.x: non-compliant global sshd entries commented out, Match blocks left alone
- 5.1.x: main sshd_config cleaned as well as the drop-ins, 00-cis.conf edits skipped in check mode until it exists
- 5.2.10: stricter timestamp_timeout values kept
- 5.3.2.x: authselect select keeps enabled features, PAM edits follow the selected profile
- 5.3.3.1.1: non-compliant faillock deny values commented out
- 5.4.1.x: benchmark user selection, create_home off
- 5.4.2.2: GID 0 users moved to their own group instead of removed
- 5.4.2.7, 5.4.2.8: system accounts selected by UID
- 5.4.3.1: nologin lines commented out
- 5.4.3.2: other TMOUT values above the limit corrected
- 5.4.3.4: weak umask anywhere on a line corrected, symbolic values kept
- 6.1.2.x: skipped without rsyslog, leading whitespace handled
- 6.1.3.1: log owner and group per benchmark class, symlinks followed
- 6.2.2.x: extra auditd.conf keys follow the 6.2.2 rules and skip containers
- 6.3.x: cronie for the AIDE job, audit tools config skipped without AIDE
- 7.1.11: benchmark path exclusions on the world-writable search
- 7.2.8: ACLs only on existing homes; 7.2.9: dot file owner by longest home match
- molecule localhost and wsl scenarios run the audit
- 5.3.3.2.x: conflicting pwquality settings commented out
- 5.4.2.6, 5.4.3.3: stricter umask values kept
- 6.1.3.1: files outside /var/log skipped
- /tmp handler starts tmp.mount when it is not running
- audit bridge: system_is_ec2 passed
