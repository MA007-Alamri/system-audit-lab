# ZTA Component Definitions

## Policy Engine (PE)

The Policy Engine (PE) is the main decision-making component in a Zero Trust Architecture. Its role is to evaluate every access request before allowing a user to reach a protected resource. Instead of trusting users based on their network location, the PE checks multiple security signals in real time.

These signals may include user identity, device security status, and network conditions. Based on the organization’s policies, the PE decides whether access should be granted, denied, or require additional verification. In the Golden State Water Treatment Facility scenario, the PE ensures that access to the HR Employee PII Database is carefully reviewed before approval.

## Policy Administrator (PA)

The Policy Administrator (PA) is responsible for carrying out the decision made by the Policy Engine. Once the PE determines the outcome of an access request, the PA either creates a secure session or blocks the connection.

If access is approved, the PA establishes a controlled session between the user and the database. If access is denied, it prevents communication from reaching the resource. The PA makes sure that the decision from the PE is properly enforced.

## Policy Enforcement Point (PEP)

The Policy Enforcement Point (PEP) is the component that directly controls access to the protected system. It acts as the gatekeeper between users and the HR Employee PII Database.

The PEP allows or blocks traffic based on instructions from the Policy Administrator. This ensures that no user can bypass the Zero Trust process. In some cases, the PEP may also monitor the session and terminate it if suspicious activity is detected.

# Core Principle Application

Chosen Principle: Verify Explicitly

The Verify Explicitly principle means that every access request must be validated using all available security information. Trust is not assumed, even for internal employees.

In this scenario, when an HR employee attempts to access the PII database, the Policy Engine performs several checks. First, it verifies the user’s identity using corporate credentials and multi-factor authentication (MFA). Second, it checks the device posture to confirm that the operating system is updated and endpoint protection is active. Third, it evaluates the network connection to ensure the request comes from an approved location or secure VPN.

If all conditions meet the policy requirements, access is granted. If any risk is detected, access may be denied or require additional verification. This approach helps protect sensitive employee information and reduces the risk of unauthorized exposure.

# Simplified Policy Table

| Policy Requirement (Signal) | Condition to be Met by User | Action if Condition is Met |
|-----------------------------|-----------------------------|----------------------------|
| User Identity | Valid corporate credentials and MFA enabled | Grant Access |
| Device Posture | Device meets security baseline requirements | Grant Access |
| Network Context | Connection from approved network or secure VPN | Grant Access |

# Git Repository Metadata

Project: Lab 6 - Zero Trust Policy  
Filename: ZT-Policy-Profile.md  
Commit Message: Completed Lab 6 – Zero Trust Policy Profile  
Due Date: March 2, 2026
