# Service Level Agreement (SLA)
## MBS E-Invoicing Service Provider

**Between:** [Your Company Name] ("Service Provider")  
**And:** Taxpayer/Client ("Client")

**Effective Date:** [Date]  
**Agreement Period:** 12 months (renewable)  
**Document Version:** 1.0

---

## 1. Introduction and Scope

This Service Level Agreement (SLA) defines the terms and conditions for e-invoicing services provided by [Your Company Name] to taxpayers and businesses utilizing the Nigeria Merchant Buyer Solution (MBS) e-invoicing framework.

### 1.1 Services Covered
- Access Point Provider (APP) services for PEPPOL network connectivity
- E-invoice validation, transmission, and receipt
- ERP system integration and support
- Real-time tax reporting to FIRS
- Digital signature and security services
- Technical support and customer service

### 1.2 Service Standards
All services shall comply with:
- MBS PEPPOL Authority requirements
- PEPPOL BIS specifications and ISO/IEC 6523 standards
- Federal Inland Revenue Service (FIRS) regulations
- NITDA Data Protection Regulation (NDPR)

---

## 2. Service Availability

### 2.1 Uptime Guarantee
**Commitment:** 99.9% uptime per calendar month

**Calculation Method:**
```
Uptime % = (Total Minutes in Month - Downtime Minutes) / Total Minutes in Month × 100
```

**Exclusions from Downtime:**
- Scheduled maintenance (max 4 hours per month with 72-hour notice)
- Client's network or system issues
- Force majeure events
- Third-party service failures (cloud provider, FIRS API)
- Downtime resulting from Client's actions or requests

### 2.2 Scheduled Maintenance
- **Window:** Sundays 2:00 AM - 6:00 AM WAT
- **Notification:** Minimum 72 hours advance notice via email
- **Frequency:** Monthly or as required
- **Emergency Maintenance:** May be performed with 4 hours notice for critical security patches

### 2.3 Service Availability Credits

| Monthly Uptime % | Service Credit |
|------------------|----------------|
| 99.9% - 100%     | 0% (SLA met)   |
| 99.0% - 99.8%    | 10% of monthly fee |
| 98.0% - 98.9%    | 25% of monthly fee |
| Below 98.0%      | 50% of monthly fee |

**Credit Request:** Client must submit credit request within 30 days of incident with supporting documentation.

---

## 3. Performance Standards

### 3.1 Invoice Processing

| Metric | Target | Measurement |
|--------|--------|-------------|
| Invoice validation time | < 2 seconds | 95th percentile |
| Invoice transmission time | < 5 seconds | 95th percentile |
| End-to-end delivery | < 30 seconds | Average |
| Successful delivery rate | > 99.5% | Per month |
| API response time | < 1 second | 95th percentile |

### 3.2 System Capacity

| Service | Capacity |
|---------|----------|
| Concurrent API requests | 1,000+ |
| Invoices per hour (peak) | 10,000+ |
| Invoices per day | 100,000+ |
| Maximum invoice size | 50 MB (with attachments) |

### 3.3 FIRS Tax Reporting
- **Real-time Reporting:** Within 30 seconds of invoice validation
- **Success Rate:** 99.9% delivery to FIRS
- **Retry Policy:** Automatic retry every 15 minutes for up to 24 hours
- **Escalation:** Manual intervention after 3 hours of consecutive failures

---

## 4. Support Services

### 4.1 Support Channels
- **Email:** support@[yourcompany].com
- **Phone:** [Phone Number] (24/7 hotline for Critical issues)
- **Portal:** https://support.[yourcompany].com
- **Chat:** Available Monday-Friday, 8:00 AM - 6:00 PM WAT

### 4.2 Support Hours
- **Standard Support:** Monday-Friday, 8:00 AM - 6:00 PM WAT
- **After-Hours Support:** For Critical (P1) and High (P2) priority issues only
- **24/7 Monitoring:** System monitoring and automated alerts

### 4.3 Issue Priority Levels

#### Priority 1 (Critical)
- **Definition:** Complete service outage, no invoices can be processed, security breach
- **Response Time:** 30 minutes
- **Resolution Target:** 4 hours
- **Communication:** Hourly updates until resolved
- **Availability:** 24/7

#### Priority 2 (High)
- **Definition:** Major functionality impaired, affecting multiple users, FIRS reporting failure
- **Response Time:** 2 hours
- **Resolution Target:** 8 business hours
- **Communication:** Every 4 hours until resolved
- **Availability:** 24/7

#### Priority 3 (Medium)
- **Definition:** Non-critical functionality issue, affecting single user or workflow
- **Response Time:** 4 business hours
- **Resolution Target:** 2 business days
- **Communication:** Daily updates
- **Availability:** Business hours

#### Priority 4 (Low)
- **Definition:** General inquiries, feature requests, documentation issues
- **Response Time:** 8 business hours
- **Resolution Target:** 5 business days
- **Communication:** As needed
- **Availability:** Business hours

### 4.4 Escalation Process

**Level 1:** Support Engineer (Initial response)  
**Level 2:** Senior Technical Specialist (After 50% of resolution target time)  
**Level 3:** Technical Manager (After 75% of resolution target time)  
**Level 4:** Service Delivery Manager (If target time exceeded)

---

## 5. Data Security and Privacy

### 5.1 Security Commitments
- **Encryption in Transit:** TLS 1.3 for all data transmission
- **Encryption at Rest:** AES-256 for all stored data
- **Authentication:** Multi-factor authentication (MFA) for all administrative access
- **Access Control:** Role-based access control (RBAC) with principle of least privilege
- **Security Monitoring:** 24/7 security monitoring with SIEM tools
- **Penetration Testing:** Quarterly external security audits

### 5.2 Data Protection
- **NDPR Compliance:** Full compliance with NITDA Data Protection Regulation
- **Data Residency:** All production data stored in African cloud regions (South Africa)
- **Data Retention:** Invoice data retained for 7 years as per FIRS requirements
- **Data Backup:** Hourly automated backups with 90-day retention
- **Data Portability:** Client can export data in standard formats upon request

### 5.3 Incident Response
- **Security Incident Notification:** Within 2 hours of confirmation
- **Breach Investigation:** Complete within 72 hours
- **Remediation:** Immediate action to contain and resolve
- **Documentation:** Full incident report provided within 5 business days

### 5.4 Compliance Certifications
- ISO 27001 - Information Security Management
- SOC 2 Type II - Service Organization Controls
- PCI DSS - Payment Card Industry Data Security Standard
- PEPPOL Compliance - OpenPEPPOL specifications

---

## 6. Data Backup and Disaster Recovery

### 6.1 Backup Policy
- **Frequency:** Hourly incremental backups, daily full backups
- **Retention:** 90 days for active backups, 7 years for archival
- **Location:** Geographically separate Azure regions (South Africa North & West)
- **Testing:** Monthly backup restoration tests
- **Access:** Client can request data restoration within 24 hours

### 6.2 Disaster Recovery
- **Recovery Time Objective (RTO):** < 2 hours
- **Recovery Point Objective (RPO):** < 5 minutes
- **DR Site:** Fully redundant infrastructure in secondary AWS region (Cape Town)
- **Failover:** Automated failover with manual approval
- **DR Testing:** Quarterly disaster recovery drills

### 6.3 Business Continuity
- **Redundancy:** Multi-cloud architecture (Azure primary, AWS secondary)
- **Load Balancing:** Automatic traffic distribution across availability zones
- **Geographic Distribution:** Services distributed across multiple data centers
- **Emergency Procedures:** Documented procedures for all critical scenarios

---

## 7. Onboarding and Implementation

### 7.1 Standard Onboarding Timeline
- **Account Setup:** 1 business day from documentation submission
- **Sandbox Access:** Immediate upon account activation
- **ERP Integration (Simple):** 3-5 business days
- **ERP Integration (Complex):** 10-15 business days
- **Production Go-Live:** Within 2 business days of successful testing

### 7.2 Implementation Support
- **Dedicated Integration Engineer:** For first 30 days
- **Training Sessions:** Up to 5 hours of user training included
- **Documentation:** Complete API documentation and integration guides
- **Sandbox Environment:** Unlimited testing access
- **Technical Review:** Pre-production technical assessment

---

## 8. Service Monitoring and Reporting

### 8.1 Real-Time Monitoring
Client portal provides access to:
- Invoice submission status and history
- API usage statistics and performance metrics
- System health and availability dashboard
- FIRS reporting status and compliance logs
- Support ticket status and history

### 8.2 Monthly Service Reports
Service Provider will provide monthly reports including:
- Service availability percentage and downtime summary
- Invoice processing volumes and success rates
- Support ticket metrics (response time, resolution time)
- Security incidents and resolutions
- System performance statistics

### 8.3 Performance Reviews
- **Quarterly Business Review (QBR):** Review of SLA compliance and service improvements
- **Annual Review:** Comprehensive review of services, SLA updates, and strategic planning

---

## 9. Client Responsibilities

### 9.1 Client Obligations
- Provide accurate business information and valid Tax Identification Number (TIN)
- Maintain accurate contact information for notifications and support
- Ensure ERP/accounting systems produce valid invoice data
- Comply with MBS technical specifications for invoice formats
- Promptly report issues and provide necessary information for troubleshooting
- Maintain security of API credentials and access credentials
- Implement SSL/TLS for API communications
- Notify Service Provider of changes in business operations affecting service usage

### 9.2 Client-Side Requirements
- Internet connectivity with minimum 10 Mbps bandwidth
- Compatible ERP/accounting system or ability to integrate via API
- Valid email address for communications and notifications
- Browser requirements: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+

---

## 10. Pricing and Payment Terms

### 10.1 Service Fees
Pricing is based on selected service tier:

| Tier | Monthly Fee | Invoices/Month | Support Level |
|------|-------------|----------------|---------------|
| Starter | ₦50,000 | Up to 500 | Email & Portal |
| Business | ₦150,000 | Up to 2,500 | Email, Phone, Portal |
| Enterprise | ₦500,000 | Up to 10,000 | Priority 24/7 Support |
| Custom | Negotiated | Unlimited | Dedicated Account Manager |

**Additional Fees:**
- Excess invoice processing: ₦50 per invoice above tier limit
- Custom ERP integration: ₦200,000 - ₦1,000,000 (one-time)
- Premium support: ₦100,000/month (24/7 phone support for all priorities)
- Training sessions: ₦50,000 per session (beyond included hours)

### 10.2 Payment Terms
- **Billing Cycle:** Monthly in advance
- **Payment Due:** Within 14 days of invoice date
- **Payment Methods:** Bank transfer, direct debit
- **Late Payment:** 2% interest per month on overdue amounts
- **Suspension:** Service may be suspended after 30 days non-payment with 7-day notice

### 10.3 Price Changes
- Service Provider may adjust pricing with 60 days written notice
- Existing Clients receive 90-day grandfathering of current rates

---

## 11. Termination and Exit

### 11.1 Termination by Client
- **Notice Period:** 30 days written notice
- **Early Termination:** No penalty after minimum 6-month commitment
- **Refund Policy:** Pro-rated refund for unused prepaid services

### 11.2 Termination by Service Provider
Service Provider may terminate with 60 days notice for:
- Client breach of agreement terms
- Non-payment after 60 days
- Violation of MBS governance requirements
- Illegal or fraudulent activity

### 11.3 Data Export and Transition
Upon termination:
- Client receives complete data export in standard formats (JSON, XML, CSV)
- **Data Retention:** 90 days after termination for retrieval
- **Transition Support:** Up to 20 hours of support for migration (at standard rates)
- **Certificate Transfer:** Assistance with digital certificate transfer

---

## 12. Limitations and Disclaimers

### 12.1 Service Limitations
Service Provider is not liable for:
- Delays or failures caused by Client's systems, network, or data
- Third-party service failures (FIRS API, cloud providers, internet service providers)
- Force majeure events (natural disasters, war, terrorism, pandemics)
- Changes to MBS PEPPOL Authority requirements requiring system modifications
- Client's failure to meet preconditions or comply with technical specifications

### 12.2 Liability Cap
- **Maximum Liability:** Three (3) months of fees paid by Client
- **Exclusions:** Liability cap does not apply to gross negligence, willful misconduct, or data breaches caused by Service Provider

### 12.3 Warranty Disclaimer
Services are provided "as is" with respect to third-party components. Service Provider warrants services will substantially conform to this SLA but makes no warranties regarding:
- Uninterrupted or error-free operation
- Compatibility with all ERP systems
- Results obtained from service use

---

## 13. Changes to SLA

### 13.1 SLA Modifications
- Service Provider may update this SLA with 30 days notice
- Material changes require Client consent
- Continued use of services after notice period constitutes acceptance

### 13.2 Version Control
- Current SLA version available at: https://[yourcompany].com/sla
- Client notified of updates via email to registered address

---

## 14. Dispute Resolution

### 14.1 Escalation Process
1. **Level 1:** Service Delivery Manager (within 5 business days)
2. **Level 2:** Director of Operations (within 10 business days)
3. **Level 3:** Mediation by mutually agreed third party
4. **Level 4:** Arbitration under Nigerian Arbitration and Conciliation Act

### 14.2 Governing Law
This SLA is governed by the laws of the Federal Republic of Nigeria.

### 14.3 Jurisdiction
Disputes shall be resolved in Lagos State courts or through arbitration in Lagos, Nigeria.

---

## 15. Contact Information

### Service Provider
**Company Name:** [Your Company Name]  
**Address:** [Your Business Address]  
**Email:** sla@[yourcompany].com  
**Phone:** [Support Number]  
**Website:** https://[yourcompany].com

### SLA Questions and Concerns
**SLA Manager:** [Name]  
**Email:** sla-manager@[yourcompany].com  
**Phone:** [Direct Number]

### Emergency Contact
**24/7 Hotline:** [Emergency Number]  
**Critical Issues Email:** critical@[yourcompany].com

---

## 16. Acceptance

By using the services or signing the service agreement, Client acknowledges they have read, understood, and agree to be bound by this Service Level Agreement.

**Service Provider:**  
Name: ________________________________  
Title: ________________________________  
Signature: ____________________________  
Date: ________________________________

**Client:**  
Company Name: ________________________  
Authorized Representative: ______________  
Title: ________________________________  
Signature: ____________________________  
Date: ________________________________

---

## Appendix A: Definitions

**Access Point (AP):** Service enabling businesses to send and receive e-invoices via the PEPPOL network

**Downtime:** Period when service is unavailable or performing below specified thresholds

**E-Invoice:** Electronic invoice compliant with MBS PEPPOL specifications

**ICD 0244:** Nigeria's international identifier code for digital identity assignment

**MBS:** Merchant Buyer Solution - Nigeria's national e-invoicing framework

**PEPPOL:** Pan-European Public Procurement Online - international e-procurement network standard

**RTO (Recovery Time Objective):** Maximum acceptable time to restore service after disruption

**RPO (Recovery Point Objective):** Maximum acceptable data loss measured in time

**SMP (Service Metadata Publisher):** Registry of all participants in the MBS e-invoicing network

**UBL:** Universal Business Language - XML-based standard for business documents

---

## Appendix B: Technical Specifications

### API Endpoints
- **Production:** https://api.[yourcompany].com/v1
- **Sandbox:** https://sandbox-api.[yourcompany].com/v1
- **Status Page:** https://status.[yourcompany].com

### Supported Invoice Formats
- PEPPOL BIS Billing 3.0
- UBL 2.1 (Invoice and Credit Note)
- JSON (proprietary format with auto-conversion)

### Integration Methods
- REST API (JSON/XML)
- SOAP Web Services
- SFTP file transfer
- Web portal manual upload

### System Requirements
- TLS 1.3 support
- OAuth 2.0 authentication
- Webhook support for real-time notifications
- API rate limiting: 100 requests per minute (adjustable by tier)

---

**Document Control**  
**Version:** 1.0  
**Date:** November 5, 2025  
**Next Review:** May 5, 2026  
**Document Owner:** Service Delivery Manager  
**Classification:** Public

---

*This SLA is designed to ensure reliable, secure, and compliant e-invoicing services aligned with MBS PEPPOL Authority standards and Nigerian regulatory requirements.*
