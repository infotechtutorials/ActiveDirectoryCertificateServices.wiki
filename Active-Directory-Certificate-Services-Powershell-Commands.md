# Issuing SSL Certificates for Linux Using AD CS

PowerShell commands used in the InfotechTR YouTube tutorial.

## 1. List Certificate Templates

```powershell
certutil -ADTemplate
```

## 2. Publish a Certificate Template

**Generic:**

```powershell
certutil -config "<CA-Server>\<CA-Name>" -SetCATemplates "+<TemplateName>"
```

**Example:**

```powershell
certutil -config "ca-01.ad.infotechtr.ca\INFOTECHTR-MASTER-CA" -SetCATemplates +InfotechTRWebServer
```

## 3. List Published Certificate Templates

**Generic:**

```powershell
certutil -config "<CA-Server>\<CA-Name>" -CATemplates
```

**Example:**

```powershell
certutil -config "ca-01.ad.infotechtr.ca\INFOTECHTR-MASTER-CA" -CATemplates
```

## 4. Test Certificate Authority Connectivity

**Generic:**

```powershell
certutil -config "<CA-Server>\<CA-Name>" -ping
```

**Example:**

```powershell
certutil -config "ca-01.ad.infotechtr.ca\INFOTECHTR-MASTER-CA" -ping
```

## 5. Submit a Certificate Signing Request (CSR)

**Generic:**

```powershell
certreq.exe -submit -config "<CA-Server>\<CA-Name>" -attrib "CertificateTemplate:<TemplateName>" "<CSR-Path>" "<Certificate-Output-Path>"
```

**Example:**

```powershell
certreq.exe -submit -config "ca-01.ad.infotechtr.ca\INFOTECHTR-MASTER-CA" -attrib "CertificateTemplate:InfotechTRWebServer" "C:\cert\webadmin\webadmin.csr" "C:\cert\webadmin\webadmin.cer"
```

## 6. View Certificate Request Details

**Generic:**

```powershell
certutil -dump "<CSR-Path>"
```

**Example:**

```powershell
certutil -dump "C:\cert\webadmin\webadmin.csr"
```

## 7. View Issued Certificate Details

**Generic:**

```powershell
certutil -dump "<Certificate-Path>"
```

**Example:**

```powershell
certutil -dump "C:\cert\webadmin\webadmin.cer"
```

## 8. Export the CA Certificate

**Generic:**

```powershell
certutil -config "<CA-Server>\<CA-Name>" -ca.cert "<Output-Path>"
```

**Example:**

```powershell
certutil -config "ca-01.ad.infotechtr.ca\INFOTECHTR-MASTER-CA" -ca.cert "C:\cert\webadmin\rootca.cer"
```

## Microsoft Documentation

- [Certreq](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certreq_1)
- [Certutil](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certutil)
