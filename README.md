# Bastion Host (Jump Server)

## 🔵 What is a Bastion Host?

A **Bastion Host** is an EC2 instance placed in a **Public Subnet** that acts as a secure gateway to access EC2 instances running in **Private Subnets**.

![host](./Bastion-Host.png)

---

## 🔵 Why Do We Need a Bastion Host?

- Securely access private EC2 instances
- Prevent direct internet access to private servers
- Reduce the attack surface
- Centralize SSH access
- Improve security

---

## 🔵 Where is it Placed?

- Public Subnet
- Has a Public IP or Elastic IP
- Connected to an Internet Gateway

---

## 🔵 Private EC2 Requirements

- Located in a Private Subnet
- No Public IP
- Security Group allows SSH only from the Bastion Host

---

## 🔵 Connection Flow

```text
Admin Laptop
      │
      │ SSH
      ▼
Bastion Host (Public Subnet)
      │
      │ SSH
      ▼
Private EC2 (Private Subnet)
```

---

## 🔵 Security Group Rules

### Bastion Host

**Inbound**

- SSH (Port 22) from Your Public IP

**Outbound**

- SSH to Private EC2

### Private EC2

**Inbound**

- SSH (Port 22) from Bastion Host Security Group

---

## 🔵 Connect to Bastion Host

```bash
ssh -i mykey.pem ec2-user@<Bastion-Public-IP>
```

---

## 🔵 Using SSH Agent Forwarding

```bash
ssh -A -i mykey.pem ec2-user@<Bastion-Public-IP>
```

Then connect to the private instance:

```bash
ssh ec2-user@<Private-EC2-Private-IP>
```

---

## 🔵 Advantages

- Better security
- No Public IP for private servers
- Single entry point for SSH
- Easy access management

---

## 🔵 Disadvantages

- Single point of failure
- Requires maintenance
- Additional EC2 cost

---

## 🔵 Best Practices

- Allow SSH only from your IP
- Use SSH Agent Forwarding
- Disable password authentication
- Keep the Bastion Host updated
- Monitor login activity

---

# Bastion Host Demo (Production Flow)

## 🔵 Step 1: Create a VPC

**AWS Console → VPC → Create VPC**

- Name: `prod-vpc`
- IPv4 CIDR: `10.0.0.0/16`

---

## 🔵 Step 2: Create Subnets

**AWS Console → VPC → Subnets → Create Subnet**

Create two subnets:

### Public Subnet

- Name: `public-subnet-1`
- CIDR: `10.0.1.0/24`
- Enable **Auto-assign Public IPv4 Address**

### Private Subnet

- Name: `private-subnet-1`
- CIDR: `10.0.2.0/24`
- Keep **Auto-assign Public IPv4 Disabled**

---

## 🔵 Step 3: Create an Internet Gateway

**AWS Console → VPC → Internet Gateways → Create Internet Gateway**

- Name: `prod-igw`

After creating:

- Select Internet Gateway
- Click **Actions → Attach to VPC**
- Select `prod-vpc`

---

## 🔵 Step 4: Create Public Route Table

**AWS Console → VPC → Route Tables → Create Route Table**

- Name: `public-rt`
- VPC: `prod-vpc`

### Associate Public Subnet

**Subnet Associations → Edit**

Select:

- `public-subnet-1`

### Add Internet Route

**Routes → Edit Routes**

Add:

| Destination | Target                        |
| ----------- | ----------------------------- |
| `0.0.0.0/0` | Internet Gateway (`prod-igw`) |

Now every resource inside the public subnet can access the Internet.

---

## 🔵 Step 5: Create Private Route Table

**AWS Console → VPC → Route Tables → Create Route Table**

- Name: `private-rt`
- VPC: `prod-vpc`

### Associate Private Subnet

**Subnet Associations → Edit**

Select:

- `private-subnet-1`

> Do **not** add an Internet Gateway route here.

The private subnet remains isolated from the Internet.

---

## 🔵 Step 6: Launch Bastion Host EC2

**AWS Console → EC2 → Launch Instance**

Configuration:

- Name: `bastion-host`
- AMI: Ubuntu
- Instance Type: t2.micro (or t3.micro)
- Network: `prod-vpc`
- Subnet: `public-subnet-1`
- Auto Assign Public IP: **Enabled**
- Key Pair: Create or Select Existing

### Security Group

Inbound Rule:

| Type | Port | Source |
| ---- | ---- | ------ |
| SSH  | 22   | My IP  |

---

## 🔵 Step 7: Launch Private EC2

**AWS Console → EC2 → Launch Instance**

Configuration:

- Name: `private-server`
- AMI: Ubuntu
- Instance Type: t2.micro (or t3.micro)
- Network: `prod-vpc`
- Subnet: `private-subnet-1`
- Auto Assign Public IP: **Disabled**
- Key Pair: Same key pair used for Bastion Host

### Security Group

Inbound Rule:

| Type | Port | Source                      |
| ---- | ---- | --------------------------- |
| SSH  | 22   | Bastion Host Security Group |

> Never allow SSH from `0.0.0.0/0` to the private instance.

---

## 🔵 Step 8: Connect to Bastion Host

On your local machine:

```bash
ssh -i my-key.pem ubuntu@<Bastion-Public-IP>
```

---

## 🔵 Step 9: Copy the PEM Key to Bastion Host (Demo Only)

Copy the complete contents of your `.pem` file.

On the Bastion Host:

```bash
nano my-key.pem
```

Paste the key.

Save the file.

Give proper permissions:

```bash
chmod 400 my-key.pem
```

---

## 🔵 Step 10: Connect to the Private EC2

Copy the **Private IPv4 Address** of the private EC2.

Connect using:

```bash
ssh -i my-key.pem ubuntu@<Private-IPv4>
```

You are now logged into the Private EC2 through the Bastion Host.

---

# Better Approach (Production)

## 🔵 Why Copying the PEM Key is Not Recommended

Storing your private key on the Bastion Host is **not recommended** because:

- If the Bastion Host is compromised, the private key can be stolen.
- Anyone with the key can access other EC2 instances.
- Managing multiple keys on the Bastion Host becomes difficult.

In production environments, private keys should **never be stored on any server**.

---

## 🔵 SSH Agent Forwarding

SSH Agent Forwarding allows the Bastion Host to use your **local machine's SSH key** without copying it to the server.

The private key always remains on your laptop.

---

## 🔵 Connect Using SSH Agent Forwarding

Instead of:

```bash
ssh -i my-key.pem ubuntu@<Bastion-Public-IP>
```

Use:

```bash
ssh -A -i my-key.pem ubuntu@<Bastion-Public-IP>
```

The `-A` option forwards your local SSH agent to the Bastion Host.

---

## 🔵 Connect to the Private EC2

Once logged into the Bastion Host:

```bash
ssh ubuntu@<Private-IPv4>
```

Notice that **no PEM file is required**.

The Bastion Host automatically uses the key from your local machine through SSH Agent Forwarding.

---

## 🔵 Connection Flow

```text
Local Machine
      │
      │ ssh -A
      ▼
Bastion Host (Public Subnet)
      │
      │ ssh
      ▼
Private EC2 (Private Subnet)
```

---

## 🔵 Production Best Practice

- Keep the Bastion Host in a Public Subnet.
- Keep application servers in Private Subnets.
- Allow SSH to the Bastion Host only from your public IP.
- Allow SSH to Private EC2 only from the Bastion Host Security Group.
- Never store private keys on EC2 instances.
- Use SSH Agent Forwarding or AWS Systems Manager Session Manager for secure access.

---

## 🔵 Alternative

**AWS Session Manager**

- No Public IP required
- No Port 22 required
- No SSH keys required
- Secure and fully audited

---

## 🔵 Summary

- Bastion Host is a secure Jump Server.
- Placed in a Public Subnet.
- Used to access Private EC2 instances.
- Private EC2 remains inaccessible from the internet.
- SSH Agent Forwarding keeps your private key on your local machine.
- AWS Session Manager is the recommended modern alternative.
