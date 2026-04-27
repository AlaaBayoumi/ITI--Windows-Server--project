# ITI--Windows-Server--project


## 📌 Overview

This project demonstrates the implementation of a complete Windows Server environment including Active Directory Domain Services (AD DS), DHCP, Group Policy, File Sharing, VPN, RRAS, and Storage Management.

---

## 🖥️ Part 1: Domain Controller Setup

* Install Windows Server
* Configure as **Primary Domain Controller (PDC)**
* Domain Name:

  ```
  ITISYSADMIN.com
  ```

---

## 👥 Part 2: Users, Groups, and OU

### Organizational Units (OU)

* IT Department
* HR Department
* Sales Department

### Users

Each department contains 5 users:

* IT1 → IT5
* HR1 → HR5
* Sales1 → Sales5

### Manager Role

* One user per department is assigned as Manager
* Permissions:

  * Reset passwords
  * Create users
  * Manage users within the same OU

---

## 🌐 Part 3: DHCP Configuration

### Network:

```
10.0.0.0/24
```

### Settings:

* Excluded IP:

  ```
  10.0.0.1
  ```
* Reservation:

  ```
  10.0.0.100 → based on MAC address
  ```
* MAC Filtering:

  * Allow known MAC addresses
  * Deny unknown devices

### Backup DHCP:

* Backup configuration after setup

---

## ⏰ Part 4: Logon Restrictions

* Days: Saturday → Thursday
* Time: 9:00 AM → 4:00 PM

### Additional:

* Each user can log in only from their assigned computer

---

## 📁 Part 5: Shared Folder

### Location:

```
E:\SharedData
```

### Permissions:

* HR → Read
* Sales → Change
* IT → Full Control

---

## 💾 Part 6: Disk Quota

### Users:

* IT2
* Sales2

### Limit:

```
200 MB
```

---

## ⚙️ Part 7: Group Policy (GPO)

### Applied Policies:

#### A. Restrict Drive Access

* Prevent users from accessing "This PC" drives

#### B. Change Wallpaper

* Apply a standard wallpaper for all users

#### C. Logon Script

* Run a script to open Calculator at logon

#### D. Backup GPO

* Backup all configured policies

---

## 🌳 Part 8: Child Domain Controller

* Create Child Domain:

  ```
  NEWGRC.ITISYSADMIN.com
  ```

---

## 🔄 Part 9: Replication Test

* Create user:

  ```
  test
  ```
* From PDC
* Verify it appears on Child DC

---

## 🔐 Part 10: VPN Configuration

* Configure VPN service on the server
* Allow remote client access

---

## 🌍 Part 11: RRAS Configuration

* Enable Routing and Remote Access Service (RRAS)
* Configure routing and VPN support

---

## 💽 Part 12: Disk Management

### Create 3 Volumes:

1. **Spanned Volume**

   * Used for combining disk space

2. **Striped Volume (RAID 0)**

   * Used for improved performance (write speed)

3. **Fault Tolerant Volume**

   * RAID 1 or RAID 5 for redundancy

---

## 🧪 Part 13: Testing

* Join clients to the domain
* Test the following:

  * Logon restrictions
  * GPO application
  * Shared folder permissions
  * DHCP IP assignment
  * VPN connectivity

---

## ✅ Final Notes

* Ensure all services are working correctly
* Verify permissions and policies
* Test from multiple client machines

---

## 🎯 Outcome

After completing the project:

* Fully functional domain environment
* Centralized management using Active Directory
* Secure access with policies and permissions
* Network services (DHCP, VPN, RRAS) are operational
* Storage and backup configurations are properly applied

---
