# Datasets and presets

Path: Cortex Cloud Posture Management > Cortex Cloud XQL > Get started with XQL > Datasets and presets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cloud-xql/get-started-with-xql/datasets-and-presets
Products: cortex-cloud-posture, cortex-cloud
Summary: The Cortex Query Language supports built-in datasets, custom datasets, and presets.
Part: 4 of 5
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| VPN logs (subset of `xdr_data`)                                                                                                                        | VPN logs, such as GlobalProtect: `vpn_logs`
&gt; **Note:**
&gt; The fields contained in this dataset are a subset of the fields in the `xdr_data` dataset.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Windows Endpoints using Cortex XDR Forensics Add-on                                                                                                    | - `forensics_amcache`
- `forensics_application_resource_usage`
- `forensics_arp_cache`
- `forensics_background_activity_monitor`
- `forensics_chrome_history`
- `forensics_cid_size_mru`
- `forensics_command_history`
- `forensics_dns_cache`
- `forensics_edge_anaheim_history`
- `forensics_edge_spartan_history`
- `forensics_event_log`
- `forensics_file_access`
- `forensics_file_listing`
- `forensics_firefox_history`
- `forensics_handles`
- `forensics_hosts_file`
- `forensics_internet_explorer_history`
- `forensics_jumplist`
- `forensics_last_visited_pidl_mru`
- `forensics_log_me_in`
- `forensics_net_sessions`
- `forensics_network`
- `forensics_network_connectivity_usage`
- `forensics_network_data_usage`
- `forensics_open_save_pidl_mru`
- `forensics_port_listing`
- `forensics_prefetch`
- `forensics_process_execution`
- `forensics_process_listing`
- `forensics_psreadline`
- `forensics_recent_files`
- `forensics_recentfilecache`
- `forensics_recycle_bin`
- `forensics_registry`
- `forensics_remote_access`
- `forensics_seven_zip_folder_history`
- `forensics_shellbags`
- `forensics_shimcache`
- `forensics_team_viewer`
- `forensics_typed_paths`
- `forensics_typed_urls`
- `forensics_user_access_logging`
- `forensics_user_assist`
- `forensics_windows_activities`
- `forensics_winrar_arc_history`
- `forensics_word_wheel_query`
 |
| Windows event logs via Cortex XDR Windows agents                                                                                                       | `microsoft_windows_raw`
|
| Windows Event Collector (WEC)                                                                                                                          | - `xdr_data`
- `microsoft_windows_raw`