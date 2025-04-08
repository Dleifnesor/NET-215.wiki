# LAB 11-2: DNS and NSLOOKUP

## Objective
Observe the function of DNS hierarchy and resolution using the `nslookup` command.

---

## Lab Steps

### I. Basic nslookup Usage

1. **Run nslookup**:
   - If experiencing `DNS request timed out` errors:
     ```bash
     nslookup
     > server 8.8.8.8
     ```

2. **Simple Query**:
   ```bash
   nslookup www.champlain.edu
   ```
   - Output should display:
     - Address of the DNS server queried
     - IP address of the hostname

3. **Interactive Mode**:
   ```bash
   nslookup
   ```
   - You will see a `>` prompt.
   - Enter any hostname to resolve.

4. **Query Name Server Records (NS)**:
   ```bash
   > set type=ns
   > champlain.edu.
   ```

5. **Query ROOT Zone Servers**:
   ```bash
   > .
   ```

6. **Query TLD Servers**:
   ```bash
   > edu.
   > com.
   > net.
   ```
   - Explore other TLDs from [IANA Root Zone Database](https://www.iana.org/domains/root/db)

![image](https://github.com/user-attachments/assets/8f127d18-6e2c-4b61-bde7-aceeeeec73e8)


---

### II. MX Records

1. **Set type to MX**:
   ```bash
   > set type=mx
   ```

2. **Lookup the following domains**:
   ```bash
   > hotmail.com
   > champlain.edu.
   > mymail.champlain.edu
   > gmail.com (or another domain you're familiar with)
   ```

![image](https://github.com/user-attachments/assets/a0faf8a7-fe52-4124-9874-b3054c723d50)


---

### III. Querying Specific DNS Servers

1. **Exit current session**:
   ```bash
   > exit
   ```

2. **Start new session with Google DNS**:
   ```bash
   nslookup
   > server 8.8.8.8
   ```

3. **Try a few hostname resolutions**:
   ```bash
   > www.google.com
   > www.champlain.edu
   ```

---

### IV. Using Quad 9 DNS

1. **Set server to Quad 9**:
   ```bash
   nslookup
   > server 9.9.9.9
   ```

2. **Resolve** `isitblocked.org`:
   ```bash
   > isitblocked.org
   ```

![image](https://github.com/user-attachments/assets/02c0c2c1-86af-406f-8491-4abcdeb69215)

---
