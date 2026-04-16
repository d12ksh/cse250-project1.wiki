# Email Service Design (Resend API)


The system requires sending emails for two primary purposes:

* notifying the admin about new contact form submissions
* sending confirmation emails to users

Initially, traditional SMTP-based solutions such as Nodemailer were considered. However, the final implementation uses the Resend API for email delivery.

---

## Limitations of SMTP (Nodemailer)

Nodemailer relies on SMTP servers (e.g., Gmail), which introduce several challenges:

### 1. Authentication Complexity

* Requires username and password or app-specific passwords
* Gmail blocks or restricts automated access
* Requires enabling “less secure apps” or OAuth setup

---

### 2. Network Restrictions

In cloud environments (such as Railway), SMTP connections often fail due to:

* blocked ports (e.g., 465, 587)
* IPv6 connectivity issues
* firewall restrictions

These issues lead to errors such as:

* connection timeouts
* authentication failures
* unreachable SMTP servers

---

### 3. Reliability Issues

SMTP-based systems are:

* slower due to direct server communication
* prone to failures under network instability
* difficult to debug in production environments

---

## Why Resend API Was Chosen

Resend is an API-based email service that eliminates the need for SMTP.

---

### 1. HTTP-Based Communication

Instead of SMTP, Resend uses HTTPS requests:

* no port blocking issues
* works reliably in cloud deployments
* simpler integration with Node.js

---

### 2. Simplified Authentication

* uses a single API key
* no need for passwords or OAuth
* easy to manage via environment variables

---

### 3. Improved Reliability

* handled by Resend infrastructure
* better delivery consistency
* reduced failure rates compared to SMTP

---

### 4. Developer-Friendly Integration

* simple API interface
* integrates easily with existing backend
* supports structured email sending

---

## Implementation Details

The system uses Nodemailer as a wrapper, but the actual email delivery is handled via the Resend API.

### Flow:

1. Backend receives form submission
2. Email content is generated
3. Request is sent to Resend API
4. Email is delivered to:

   * admin
   * user

---

## Email Types

### Admin Email

* contains full user details
* used for monitoring incoming requests

---

### User Email

* confirmation message
* includes submitted subject and message

---

## Design Justification

The decision to use Resend over SMTP was based on:

* deployment compatibility
* reliability in cloud environments
* reduced configuration complexity
* improved maintainability

---

## Scalability Consideration

Using an API-based email service allows:

* easy scaling for high email volume
* integration with additional features (tracking, analytics)
* consistent behavior across environments

---

## Conclusion

The use of Resend API ensures a more stable and scalable email system compared to traditional SMTP solutions. While Nodemailer is widely used, API-based email delivery is more suitable for modern cloud-based applications.

---
