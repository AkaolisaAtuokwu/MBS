# Use Case Document
## for MBS E-Invoicing Service Provider Platform

**Prepared by:** [Your Name]  
**Organization:** [Your Company Name]  
**Date Created:** November 5, 2025

---

## Revision History

| Name | Date | Reason For Changes | Version |
|------|------|-------------------|---------|
| [Your Name] | November 5, 2025 | Initial document creation | 1.0 |
|  |  |  |  |
|  |  |  |  |

---

## Use Case 1: Business Onboarding to MBS Platform

### Use Case ID: 1.1

### Use Case Name: Onboard Business to MBS E-Invoicing Network

**Created By:** [Your Name]  
**Date Created:** November 5, 2025  
**Last Updated By:** [Your Name]  
**Date Last Updated:** November 5, 2025

**Actor:** Service Provider Administrator, Business Client

**Description:**  
This use case describes the process of registering and onboarding a new business entity to the MBS e-invoicing platform, including verification, configuration, and activation on the PEPPOL network.

**Preconditions:**
1. Business has valid Tax Identification Number (TIN)
2. Business has active CAC registration
3. Service Provider has active MBS certification
4. Network connectivity to MBS platform is available

**Postconditions:**
1. Business is registered in the MBS Service Provider Directory
2. Business is assigned ICD 0244 digital identity
3. Business access credentials are generated and delivered
4. Business is discoverable on the Service Metadata Publisher (SMP)
5. Audit log entry is created

**Priority:** High

**Frequency of Use:** Daily (10-50 new businesses per day)

**Normal Course of Events:**
1. Business submits registration request with required documents (TIN, CAC certificate, business details)
2. System validates TIN format and CAC registration number
3. System checks for duplicate registration using TIN
4. Administrator reviews submitted documentation
5. System verifies business credentials with FIRS database
6. Administrator approves onboarding request
7. System generates ICD 0244 digital identity for the business
8. System creates business profile in the platform database
9. System provisions Access Point connection for the business
10. System registers business in the Service Metadata Publisher (SMP)
11. System generates access credentials (API keys, certificates)
12. System sends welcome email with credentials and onboarding documentation
13. Business receives confirmation and access to client portal

**Alternative Courses:**
- **1.1.AC.1 - Bulk Onboarding:** Administrator uploads CSV file with multiple business records; system processes batch registration and sends individual confirmations
- **1.1.AC.2 - Self-Service Registration:** Business completes online form; system auto-validates TIN with FIRS API; administrator receives notification for final approval

**Exceptions:**
- **1.1.EX.1 - Invalid TIN:** System displays error message "Invalid Tax Identification Number"; business must correct and resubmit
- **1.1.EX.2 - Duplicate Registration:** System detects existing record; displays "Business already registered" with existing account details
- **1.1.EX.3 - FIRS Verification Failure:** System queues request for manual review; administrator contacts FIRS support; retry after 24 hours
- **1.1.EX.4 - SMP Registration Failure:** System logs error; administrator receives alert; business marked as "Pending Activation"; automated retry every 2 hours

**Includes:** 
- Use Case 1.2: Configure ERP Integration
- Use Case 3.1: Generate Digital Certificate

**Special Requirements:**
- TIN validation must complete within 5 seconds
- Registration process must support 100 concurrent requests
- All sensitive data must be encrypted at rest (AES-256)
- Compliance with NITDA data protection requirements

**Assumptions:**
- FIRS verification API is available 99.5% of the time
- Businesses have valid email addresses for communication
- Administrators are available during business hours for approvals

**Notes and Issues:**
- **Issue:** Clarify handling of businesses without CAC registration (sole proprietorships)
- **Responsible:** Business Analyst | **Due Date:** November 15, 2025
- **Note:** Consider integration with CAC API for automated verification

---

## Use Case 2: Submit and Validate E-Invoice

### Use Case ID: 2.1

### Use Case Name: Submit E-Invoice to MBS Network

**Created By:** [Your Name]  
**Date Created:** November 5, 2025  
**Last Updated By:** [Your Name]  
**Date Last Updated:** November 5, 2025

**Actor:** Supplier (Invoice Sender), ERP System

**Description:**  
This use case describes the process of submitting an electronic invoice from a supplier's system through the Access Point to the MBS network for validation and delivery to the buyer.

**Preconditions:**
1. Supplier is registered and active on MBS platform
2. Supplier has valid digital certificate
3. Buyer is registered on MBS network
4. Supplier's ERP system is integrated with the Access Point
5. Invoice data meets minimum required fields

**Postconditions:**
1. Invoice is validated against MBS specifications
2. Invoice is digitally signed
3. Invoice is transmitted to buyer's Access Point
4. Invoice status is recorded in transaction log
5. FIRS receives real-time tax data
6. Supplier receives confirmation notification

**Priority:** Critical

**Frequency of Use:** Continuous (1,000+ invoices per hour during peak)

**Normal Course of Events:**
1. ERP system generates invoice in UBL format
2. System sends invoice to Access Point via API
3. Access Point validates invoice against PEPPOL BIS specifications
4. System checks mandatory fields (TIN, invoice number, date, amount, tax details)
5. System validates supplier and buyer are registered on MBS network
6. System queries SMP for buyer's Access Point endpoint
7. System calculates tax amounts and validates against FIRS rules
8. System applies digital signature using supplier's certificate
9. System assigns unique invoice identifier
10. System transmits invoice to buyer's Access Point using AS4 protocol
11. System receives delivery acknowledgment from buyer's Access Point
12. System logs transaction in audit trail
13. System sends real-time tax data to FIRS
14. System returns success response with invoice ID to ERP system
15. System sends email notification to supplier

**Alternative Courses:**
- **2.1.AC.1 - Batch Invoice Submission:** System accepts multiple invoices in single API call; validates and processes each invoice sequentially; returns summary report
- **2.1.AC.2 - Invoice Correction:** Supplier submits corrected invoice with reference to original; system validates correction reason; links invoices in audit trail

**Exceptions:**
- **2.1.EX.1 - Validation Failure:** System returns error list with specific field violations; invoice status set to "Rejected"; supplier must correct and resubmit
- **2.1.EX.2 - Buyer Not Found on Network:** System returns error "Recipient not registered on MBS"; invoice queued for 48 hours pending buyer registration
- **2.1.EX.3 - Digital Signature Failure:** System logs certificate error; sends alert to administrator; invoice held in quarantine; supplier notified to renew certificate
- **2.1.EX.4 - FIRS Reporting Failure:** Invoice delivery proceeds; system queues tax data for retry; automated retry every 15 minutes; alert after 3 failures
- **2.1.EX.5 - Buyer Access Point Unavailable:** System queues invoice for delivery; retries every 30 minutes for 24 hours; supplier notified of delay

**Includes:**
- Use Case 2.2: Validate Invoice Format
- Use Case 2.3: Apply Digital Signature
- Use Case 4.1: Report to FIRS

**Special Requirements:**
- Invoice validation must complete within 2 seconds
- Support for invoices up to 50MB (with attachments)
- 99.9% successful delivery rate
- Message retention for 7 years for compliance
- End-to-end encryption using TLS 1.3

**Assumptions:**
- Invoices are submitted in valid UBL or JSON format
- Suppliers maintain accurate buyer information
- Network latency to buyer Access Point is < 200ms

**Notes and Issues:**
- **Issue:** Define handling of invoices with foreign currency
- **Responsible:** Technical Lead | **Due Date:** November 20, 2025
- **Note:** Coordinate with FIRS on tax calculation rules for different transaction types

---

## Use Case 3: ERP System Integration

### Use Case ID: 3.1

### Use Case Name: Integrate Client ERP with MBS Access Point

**Created By:** [Your Name]  
**Date Created:** November 5, 2025  
**Last Updated By:** [Your Name]  
**Date Last Updated:** November 5, 2025

**Actor:** Integration Engineer, Client IT Administrator

**Description:**  
This use case describes the technical integration process connecting a client's ERP system to the MBS Access Point for automated e-invoice transmission and receipt.

**Preconditions:**
1. Client business is onboarded to MBS platform
2. API credentials have been generated
3. Client ERP system supports REST API or web services
4. Sandbox environment access is available
5. Integration documentation has been provided

**Postconditions:**
1. ERP system successfully communicates with Access Point
2. Test invoices validated and transmitted successfully
3. Integration moved to production environment
4. Monitoring and alerts configured
5. Client IT team trained on system operation

**Priority:** High

**Frequency of Use:** Weekly (5-20 integrations per week)

**Normal Course of Events:**
1. Integration engineer accesses sandbox environment
2. Engineer reviews API documentation and integration guide
3. Engineer configures ERP system with sandbox API endpoint and credentials
4. Engineer develops data mapping from ERP invoice format to UBL
5. Engineer implements API calls for invoice submission
6. System validates API authentication and authorization
7. Engineer submits test invoice from ERP to sandbox
8. System validates test invoice and returns response
9. Engineer reviews validation results and adjusts mapping
10. Engineer conducts end-to-end testing with multiple invoice scenarios
11. System logs all test transactions for review
12. Engineer requests production migration
13. Administrator reviews test results and approves migration
14. System provisions production API credentials
15. Engineer updates ERP configuration with production credentials
16. Engineer submits first production invoice successfully
17. System monitors integration health for 48 hours
18. Integration marked as "Active" and live

**Alternative Courses:**
- **3.1.AC.1 - Plugin Integration:** Client uses pre-built ERP plugin (SAP, Oracle); engineer installs plugin; configures connection settings; plugin auto-maps invoice fields
- **3.1.AC.2 - Manual File Upload:** Client without API capability uploads invoice files via web portal; system processes files in batch mode; returns results via email

**Exceptions:**
- **3.1.EX.1 - Authentication Failure:** System returns "Invalid credentials" error; engineer verifies API key and secret; regenerates credentials if necessary
- **3.1.EX.2 - Data Mapping Error:** System identifies missing mandatory fields; provides detailed error report; engineer adjusts ERP output configuration
- **3.1.EX.3 - ERP System Incompatibility:** System cannot parse ERP data format; engineer implements custom transformation layer; requests technical support
- **3.1.EX.4 - Production Migration Failure:** System rollback to sandbox; investigation of root cause; retry after issue resolution

**Includes:**
- Use Case 3.2: Configure API Authentication
- Use Case 3.3: Test Invoice Submission

**Special Requirements:**
- Support for SAP, Oracle, Microsoft Dynamics, Sage, QuickBooks
- API documentation in English with code examples (Node.js, PHP, Python)
- Sandbox environment available 24/7
- Maximum integration time: 5 business days
- Technical support response time: 4 hours

**Assumptions:**
- Client has technical resources capable of API integration
- ERP system can export invoice data in XML or JSON format
- Client has test data available for sandbox testing

**Notes and Issues:**
- **Issue:** Develop pre-built connectors for top 5 ERP systems in Nigerian market
- **Responsible:** Development Team | **Due Date:** December 15, 2025
- **Note:** Consider offering integration service as paid add-on for clients without technical capability

---

## Use Case 4: Real-Time Tax Reporting to FIRS

### Use Case ID: 4.1

### Use Case Name: Submit Real-Time Tax Data to FIRS

**Created By:** [Your Name]  
**Date Created:** November 5, 2025  
**Last Updated By:** [Your Name]  
**Date Last Updated:** November 5, 2025

**Actor:** MBS Platform (Automated System), FIRS API

**Description:**  
This use case describes the automated process of extracting tax-relevant data from validated invoices and transmitting it in real-time to the Federal Inland Revenue Service (FIRS) for tax compliance monitoring.

**Preconditions:**
1. Invoice has been validated and accepted
2. FIRS API endpoint is available
3. Service Provider has valid FIRS API credentials
4. Tax calculation has been completed successfully

**Postconditions:**
1. Tax data transmitted to FIRS successfully
2. FIRS acknowledgment received and logged
3. Invoice marked as "Tax Reported"
4. Compliance record updated
5. Retry queue cleared (if applicable)

**Priority:** Critical

**Frequency of Use:** Continuous (real-time with every invoice)

**Normal Course of Events:**
1. System receives validated invoice with tax data
2. System extracts tax-relevant fields (supplier TIN, buyer TIN, VAT amount, WHT amount, invoice total)
3. System formats data according to FIRS API specification
4. System authenticates with FIRS API using OAuth 2.0
5. System submits tax data payload to FIRS endpoint
6. FIRS API validates request and processes data
7. FIRS API returns success acknowledgment with transaction ID
8. System logs FIRS transaction ID with invoice record
9. System updates invoice status to "Tax Reported"
10. System updates daily compliance statistics

**Alternative Courses:**
- **4.1.AC.1 - Batch Reporting:** During FIRS system maintenance, system queues tax data; submits batch when API available; FIRS processes batch and returns summary
- **4.1.AC.2 - Amendment Reporting:** For corrected/cancelled invoices, system submits amendment record; links to original FIRS transaction ID

**Exceptions:**
- **4.1.EX.1 - FIRS API Unavailable:** System queues tax data in retry queue; attempts retry every 15 minutes; sends alert to administrator after 3 hours; escalates to FIRS support after 24 hours
- **4.1.EX.2 - Authentication Failure:** System attempts to refresh OAuth token; if refresh fails, sends critical alert; administrator must regenerate API credentials
- **4.1.EX.3 - Data Validation Error from FIRS:** FIRS rejects data due to format/content issue; system logs detailed error; flags invoice for manual review; notifies supplier of compliance issue
- **4.1.EX.4 - Network Timeout:** System retries request 3 times with exponential backoff; if all fail, queues for retry; logs incident for monitoring

**Includes:**
- Use Case 4.2: Extract Tax Data from Invoice
- Use Case 4.3: Queue Failed Transmissions

**Special Requirements:**
- Maximum reporting latency: 30 seconds from invoice validation
- 99.9% successful transmission rate
- Support for 10,000+ tax reports per hour
- Secure transmission using TLS 1.3
- Audit trail retention for 7 years
- Automated retry mechanism with exponential backoff

**Assumptions:**
- FIRS API maintains 99.5% uptime
- FIRS accepts tax data in JSON format
- Network latency to FIRS endpoint is < 500ms
- FIRS processes reports in near real-time

**Notes and Issues:**
- **Issue:** Confirm FIRS data retention and query capabilities
- **Responsible:** Compliance Officer | **Due Date:** November 12, 2025
- **Note:** Implement dashboard for monitoring FIRS reporting success rates and failures

---

## Use Case 5: Invoice Status Tracking and Notifications

### Use Case ID: 5.1

### Use Case Name: Track Invoice Lifecycle and Send Notifications

**Created By:** [Your Name]  
**Date Created:** November 5, 2025  
**Last Updated By:** [Your Name]  
**Date Last Updated:** November 5, 2025

**Actor:** Supplier, Buyer, System Administrator

**Description:**  
This use case describes how users track the status of submitted invoices throughout their lifecycle and receive automated notifications at key milestones.

**Preconditions:**
1. Invoice has been submitted to the platform
2. User has active account with proper permissions
3. Email/SMS notification preferences are configured

**Postconditions:**
1. User views current invoice status
2. Status history is displayed with timestamps
3. Relevant notifications have been sent
4. Audit log updated with user query

**Priority:** Medium

**Frequency of Use:** Continuous (multiple queries per user per day)

**Normal Course of Events:**
1. User logs into client portal
2. User navigates to "Invoice Tracking" section
3. System displays list of user's invoices with current status
4. User selects specific invoice for details
5. System retrieves invoice record from database
6. System displays invoice details and status timeline
7. System shows key events (Submitted → Validated → Transmitted → Delivered → Accepted/Rejected)
8. User views timestamps and status change history
9. System automatically sends email notification when status changes
10. User receives notification on registered email/phone
11. Notification includes invoice number, new status, and action link

**Alternative Courses:**
- **5.1.AC.1 - API Status Query:** ERP system queries invoice status via API; system returns JSON response with current status and history
- **5.1.AC.2 - Bulk Status Check:** User uploads list of invoice numbers; system generates CSV report with status of all invoices

**Exceptions:**
- **5.1.EX.1 - Invoice Not Found:** System displays "Invoice number not found"; suggests verifying invoice number; user can search by date range or buyer name
- **5.1.EX.2 - Access Denied:** User attempts to view invoice from different organization; system displays "Access denied" and logs security event
- **5.1.EX.3 - Notification Delivery Failure:** Email bounces or SMS fails; system logs failure; retries 3 times; alerts administrator if persistent failure

**Includes:**
- Use Case 5.2: Configure Notification Preferences

**Special Requirements:**
- Status query response time < 1 second
- Support for 1,000 concurrent user queries
- Notification delivery within 30 seconds of status change
- Mobile-responsive portal interface
- Support for email and SMS notifications

**Assumptions:**
- Users have valid email addresses
- SMS service provider maintains 99% uptime
- Users check notifications within 24 hours

**Notes and Issues:**
- **Note:** Consider push notifications for mobile app in future release
- **Issue:** Define notification frequency to avoid spam (e.g., digest mode)
- **Responsible:** Product Manager | **Due Date:** November 30, 2025

---

## Summary

This document provides comprehensive use cases for the MBS E-Invoicing Service Provider platform covering:

1. **Business Onboarding** - Registration and activation process
2. **Invoice Submission** - Core e-invoicing functionality
3. **ERP Integration** - Technical integration procedures
4. **Tax Reporting** - Real-time FIRS compliance
5. **Status Tracking** - User notification and monitoring

Each use case follows industry-standard documentation practices and includes normal flows, alternatives, exceptions, and technical requirements aligned with the MBS PEPPOL framework and Nigerian regulatory requirements.

---

**Document Status:** Draft v1.0  
**Next Review Date:** November 30, 2025  
**Approved By:** [Pending Approval]
