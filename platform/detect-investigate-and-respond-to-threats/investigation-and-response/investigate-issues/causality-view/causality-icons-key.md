# Causality icons key
> Use the causality icons key to interpret investigation data in causality chains in Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/causality-view/causality-icons-key, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/investigate-issues/causality-view/causality-icons-key, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-issues/causality-view/causality-icons-key

[only XSIAM]

The following tables describe the causality chain icons in Cortex XSIAM, broken down by type:

[/only]

[only XDR CLOUD-RT]

The following tables describe the causality chain icons, broken down by type:

[/only]

### **Action icons**

Causality action icons mark the actions that were taken on a process or event. Pending actions are shown with a dotted line.

| Icon | Description |
|---|---|
| [icon: Blacklist action icon][icon: Blacklist pending action icon] | Blocklist |
| [icon: Quarantine action icon][icon: Quarantine pending action icon] | Quarantine |
| [icon: Whitelist action icon][icon: Whitelist pending action icon] | Allowlist |

### **Causality alert icons**

Causality alert icons indicate the type of alert that was triggered.

| Icon | Description |
|---|---|
| | 3rd party |
| [icon: Agent causality alert icon] | XDR Agent |
| [icon: Analytics causality alert icon] | Analytics |
| [icon: BIOC causality alert icon] | BIOC |
| [icon: Firewall causality alert icon] | Firewall |
| | General alert |
| | Identity analytics |
| [icon: IOC causality alert icon] | IOC |

[only XSIAM XDR]

**Examples**

[/only]

[only CLOUD-RT]

**Example**

[/only]

A number next to the alert icon indicates that there are multiple alerts. This icon show that there are three alerts and the selected alert is a BIOC alert. You can scroll through the alerts in the **Information Overview**.

[only XSIAM CLOUD-RT]

[icon: Muliple BIOC alerts]

[/only]

[only XSIAM XDR]

This example shows AI activity from the Microsoft Copilot was detected.

[/only]

### **Cloud event icons**

Cloud event icons indicate the type of cloud event or process.

| Icon | Description |
|---|---|
| | Cloud admin |
| | Compute disks |
| | Compute instances |
| | Container escaped |
| [icon: Drive cloud event icon] | Drive |
| [icon: Exchange cloud event icon] | Exchange |
| | General resource |
| [icon: Groups cloud event icon] | Groups |
| [icon: Images cloud event icon] | Images |
| | Network |
| [icon: Onedrive cloud event icon] | Onedrive |
| | Security groups- FW rules |
| [icon: Sharepoint cloud event icon] | Sharepoint |
| [icon: Skype cloud event icon] | Skype |
| | Storage buckets |
| [icon: Subnets cloud event icon] | Subnets |
| [icon: Teams cloud event icon] | Teams |
| [icon: VPCs cloud event icon] | VPCs |

### **Event icons**

Event icons indicate the type of activity that occurred.

[only XSIAM XDR]

| Icon | Description |
|---|---|
| [icon: DotNet event icon] | AI activity |
| [icon: DotNet event icon] | DotNet |
| [icon: Event log event icon] | Event log |
| [icon: File event icon] | File |
| [icon: Firewall event icon] | Firewall |
| [icon: Host event icon] | Host |
| [icon: Host group event icon] | Host group |
| [icon: Identity analytics event icon] | Identity analytics |
| [icon: Internet event icon] | Internet |
| [icon: Malware alert event icon] | Malware |
| [icon: Mobile event icon] | Mobile |
| [icon: Module load event icon] | Module load |
| [icon: Multi user event icon] | Multi-user |
| [icon: Network event icon] | Network |
| | Potential prevention |
| [icon: Range event icon] | Range |
| [icon: Registry event icon] | Registry |
| [icon: Router event icon] | TCP Protocol |
| [icon: Server event icon] | Server |
| [icon: Unknown event icon] | Unknown event |
| [icon: User session event icon] | User session |
| [icon: VOIP event icon] | VOIP |
| [icon: VPN event icon] | VPN |

[/only]

[only CLOUD-RT]

| Icon | Description |
|---|---|
| [icon: DotNet event icon] | DotNet |
| [icon: Event log event icon] | Event log |
| [icon: File event icon] | File |
| [icon: Firewall event icon] | Firewall |
| [icon: Host event icon] | Host |
| [icon: Host group event icon] | Host group |
| [icon: Identity analytics event icon] | Identity analytics |
| [icon: Internet event icon] | Internet |
| [icon: Malware alert event icon] | Malware |
| [icon: Mobile event icon] | Mobile |
| [icon: Module load event icon] | Module load |
| [icon: Multi user event icon] | Multi-user |
| [icon: Network event icon] | Network |
| | Potential prevention |
| [icon: Range event icon] | Range |
| [icon: Registry event icon] | Registry |
| [icon: Router event icon] | TCP Protocol |
| [icon: Server event icon] | Server |
| [icon: Unknown event icon] | Unknown event |
| [icon: User session event icon] | User session |
| [icon: VOIP event icon] | VOIP |
| [icon: VPN event icon] | VPN |

[/only]

### **Left node icons**

Left node icons provide additional information about a process.

| Icon | Description |
|---|---|
| [icon: Injection left node icon] | Injected node |
| | Last actor |
| | Remote terminal session |
| [icon: RPC left node icon] | RPC |
| | Unknown process |

### **Node icons**

Node icons indicate the type of process or event that occurred in the chain.

| Icon | Description |
|---|---|
| | Adobe |
| [icon: Attachment node icon] | Attachment |
| [icon: Chrome node icon] | Chrome |
| [icon: Cloud node icon] | Remote IP Address |
| [icon: Email node icon] | Email |
| [icon: Endpoint node icon] | Endpoint |
| [icon: Excel node icon] | Excel |
| [icon: Firefox node icon] | Firefox |
| [icon: Generic process node icon] | Generic process |
| [icon: Internet Explorer node icon] | Internet Explorer |
| [icon: IP node icon] | IP address |
| [icon: Link node icon] | Link |
| [icon: mySQL node icon] | mySQL |
| [icon: Outlook node icon] | Outlook |
| [icon: Powerpoint node icon] | Powerpoint |
| [icon: Putty node icon] | Putty |
| [icon: Sender node icon] | Sender |
| [icon: Unknown node icon] | Unknown |
| [icon: User node icon] | User |
| [icon: Word node icon] | Word |

### **Other icons**

| Icons | Description |
|---|---|
| [icon: Benign] | Benign |
| [icon: Container] | Container |
| [icon: CGO text icon] | Causality Group Owner (CGO). |
| [icon: Default other icon] | Default |
| [icon: Grayware] | Grayware |
| [icon: In evaluation] | In-evaluation |
| [icon: Malware] | Malware |
| [icon: Quarantine other icon] | Quarantine |
| [icon: Still running text icon] | Still running |
| [icon: Unknown sample] | Unknown sample |
| [icon: User text icon] | User |
| [icon: WF Download other icon] | WF download |
| | WF download unsuccessful |

### **Examples**

The following example shows a XDR Agent alert was triggered on a File.

[only XSIAM]

[icon: Example Agent alert]

[/only]

In this example, a NGFW alert was triggered on a TCP Protocol that called a remote IP address, that created an unknown process.

[only XSIAM]

[icon: Example NGFW alert]

[/only]

In this example, the highlighted process node represents the real parent that executed the process. Click on the node for more details about the parent process. The pen icon on the first process nodes indicates that this process is "last actor". The syringe icon on the last process node indicates that this process is an "injected node".

[only XSIAM]

[icon: Example starting process]

[/only]

In this example, two alerts were triggered on an email that was sent to two recipients and included attachments and links.

[only XSIAM]

[icon: Example Email alert]

[/only]
