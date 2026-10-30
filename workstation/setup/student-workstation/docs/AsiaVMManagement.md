# Azure VM Operations Guide
**Virtual machine:** `NL-AI-Workshop-Desktop-asia`  
**Network Security Group:** `NL-AI-Workshop-Desktop-asia-nsg`  
**Azure portal:** https://portal.azure.com/

## 1. Start the VM

1. Sign in to the Azure portal.
2. Navigate to **Virtual machines**.
3. Select `NL-AI-Workshop-Desktop-asia`.
4. Click **Start** in the VM toolbar.
5. Wait until the VM status shows **Running**.

## 2. Stop the VM

1. Open `NL-AI-Workshop-Desktop-asia`.
2. Click **Stop** in the VM toolbar.
3. Confirm the action if prompted.
4. Wait until the VM status shows **Stopped (deallocated)**.

**Important:** Ensure users have saved their work before stopping the VM. Stopping and deallocating releases the compute resources and normally stops VM compute charges. Storage and other associated resources may continue to incur costs.

## 3. Change the VM size (scale up or down)

1. Open `NL-AI-Workshop-Desktop-asia`.
2. In the VM menu, select **Size**, usually under **Availability + scale**.
3. Review the available VM sizes, including their CPU and memory specifications.
4. Select the required size.
5. Click **Resize**.
6. Wait for the operation to complete. If Azure requires the VM to be stopped or deallocated first, follow the portal's instructions.

**Important:**
- Resizing can interrupt running workloads and Remote Desktop sessions. Schedule the change during a suitable maintenance window.
- Not all VM sizes are available in every Azure region or availability zone.
- After resizing, start the VM if it is not already running and verify the new size on the VM's **Overview** page.

## 4. Add an inbound network rule for RDS access

This procedure allows Remote Desktop Services (RDS) connections from multiple approved public IP addresses.

### Step 1 – Open the Network Security Group from the VM

1. Sign in to the Azure portal.
2. Navigate to **Virtual machines**.
3. Open `NL-AI-Workshop-Desktop-asia`.
4. In the VM menu, select **Networking**.
5. Locate the attached Network Security Group.
6. Click the NSG link `NL-AI-Workshop-Desktop-asia-nsg`.
7. In the NSG menu, select **Inbound security rules**.

### Step 2 – Add a new inbound rule

1. Click **+ Add**.
2. Configure the rule as follows:

| Setting | Value |
|---|---|
| Source | IP Addresses |
| Source IP addresses/CIDR ranges | All approved public IP addresses |
| Source port ranges | `*` |
| Destination | Any |
| Service | Custom |
| Destination port ranges | `3389` |
| Protocol | TCP |
| Action | Allow |
| Priority | An unused number, e.g. `300` |
| Name | `Allow-RDS-Approved-IPs` |
| Description | Allow RDS access from approved public IP addresses |

If your RDS service listens on a different port, use the actual configured port instead of `3389`.

### Step 3 – Enter multiple IP addresses

In **Source IP addresses/CIDR ranges**, enter all approved public IP addresses as comma-separated entries. Add `/32` to each IPv4 address to specify a single address.

Example:

`203.0.113.10/32,198.51.100.25/32,192.0.2.40/32`

These are documentation-only example addresses. Replace them with the actual approved public IP addresses.

**Important:** Use the public egress IP addresses of the users or networks connecting to the VM. Private addresses such as `192.168.x.x` generally will not work for connections arriving over the public internet.

### Step 4 – Save and verify the rule

1. Review the configuration.
2. Click **Add** to create the rule.
3. Wait for the deployment to complete.
4. Confirm that `Allow-RDS-Approved-IPs` appears under **Inbound security rules**.
5. Test the RDS connection from an approved public IP address.

### Network security considerations

- Only add IP addresses that are explicitly approved.
- Keep the rule limited to TCP port `3389`, unless your deployment uses a different port.
- Ensure that no higher-priority rule blocks the connection.
- If the connection still fails, check Windows Firewall, the RDS listener configuration and any other network controls.
- If access is through Azure Bastion, a VPN or an RD Gateway, the required network rules may differ. Configure the rule for the actual connection path.
- If RDS requires UDP as well as TCP, add a separate UDP rule only if required by your configuration.

## 5. Verify the VM and access

After completing any operation:

- Open the VM's **Overview** page.
- Confirm the expected VM status: **Running** or **Stopped (deallocated)**.
- After resizing, verify that the displayed VM size is correct.
- After changing the NSG, verify that the inbound rule exists and test connectivity from an approved IP address.

## 6. Permissions and scope

The following Azure RBAC assignments are expected to be in place:

| Role | Scope | Purpose |
|---|---|---|
| Virtual Machine Contributor | `NL-AI-Workshop-Desktop-asia` | Manage the VM lifecycle and configuration |
| Network Contributor | `NL-AI-Workshop-Desktop-asia-nsg` | Manage network security rules |

The user remains in their existing Microsoft Entra ID tenant subscription. No subscription-wide role assignment is required.

**Note:** Network Contributor allows broader network management operations than editing inbound rules alone. This is accepted in favour of convenience.

