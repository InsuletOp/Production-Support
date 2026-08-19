# Omnipod Persona Catalog

Authoritative mapping from PersonaMapping.xlsx (29 personas). Each persona is listed separately even when multiple personas share the same Permission Set Group.

Fields: **Profile**, **PSL** (Permission Set License), **PSG** (Permission Set Group API name), **Permission Sets**, **Role**.

For SOQL lookups, use the **PSG API name** in `PermissionSetGroup.DeveloperName`.

## Clinical & Training

### Field Clinical (a.k.a CSM)

Primary individuals in a territory responsible for clinical operations. Responsible for Training coordination, patient followup, provider engagement and reporting.

| Field | Value |
|-------|-------|
| Profile | Sales |
| PSL | Health Cloud Platform |
| PSG Label | Clinical Services Manager |
| PSG API Name | `Clinical_Services_Manager` |
| Role | Clinical Services Manager |
| Permission Sets | Field Clinical, Health Cloud Foundation, SSO_enabled, Omnistudio User, Omnistudio Standard User, Docusign User (not part of PSG), DocuSign Sender (not part of PSG) |

### Training Coordinator

Primary Individuals responsible for managing 3rd Party Trainers

| Field | Value |
|-------|-------|
| Profile | Sales |
| PSG Label | Training Coordinators |
| PSG API Name | `Training_Coordinators` |
| Role | Training Coordinator |
| Permission Sets | Training Coordinator, Health Cloud Foundation, SSO_enabled, Docusign User (not part of PSG), DocuSign Sender (not part of PSG) |

### Clinical Training Specialist

Responsible for Training Patients from all Territories, often facilitates Spanish speaking Training requests.

| Field | Value |
|-------|-------|
| Profile | Sales |
| PSG Label | Clinical Services Manager |
| PSG API Name | `Clinical_Services_Manager` |
| Role | Clinical Training Specialist |
| Permission Sets | Field Clinical, Health Cloud Foundation, SSO_enabled, Omnistudio User, Omnistudio Standard User, Docusign User (not part of PSG), DocuSign Sender (not part of PSG) |

## Billing & Reimbursement

### Billing

Individuals needing access to billing and related information

| Field | Value |
|-------|-------|
| Profile | Service |
| PSG Label | Reimbursement |
| PSG API Name | `Reimbursement` |
| Permission Sets | Billing, SSO_enabled |

## IT & Internal

### EA/Data Science team

EA/Data Science team

| Field | Value |
|-------|-------|
| Profile | IT |
| PSG Label | View All |
| PSG API Name | `View_All` |
| Permission Sets | View All Read Only, SSO_enabled |

### Service Delivery

Service Delivery (non Salesforce team) team that creates Users in Salesforce

| Field | Value |
|-------|-------|
| Profile | IT |
| PSG Label | Service Delivery |
| PSG API Name | `Service_Delivery` |
| Permission Sets | Service Delivery-Core Access, SSO_enabled |

### Functional Analyst

Internal IT team persona who acts as Business analyst in production.

| Field | Value |
|-------|-------|
| Profile | IT |
| PSG Label | Functional Analyst |
| PSG API Name | `Functional_Analyst` |
| Permission Sets | Functional Analyst-Core Access, SSO_enabled, IT Modify All |

### Development Support

Internal IT team persona who helps debug, customize, review logs.

| Field | Value |
|-------|-------|
| Profile | IT |
| PSG Label | Development Support |
| PSG API Name | `Development_Support` |
| Permission Sets | Development Support-Core Access, SSO_enabled, IT Modify All |

## Compliance & Privacy

### Data Privacy

Set up to enable access control and visibility for Account, Contact, Opportunity, and Training objects, ensuring sensitive data is secured and privacy regulations are enforced.

| Field | Value |
|-------|-------|
| Profile | Service |
| PSG Label | Data Privacy |
| PSG API Name | `Data_Privacy` |
| Permission Sets | View All Read Only, SSO_enabled |

### Compliance Officer / GPM

Supports Case and Incident Detail operations along with core CRM access, enabling Post-Market and Quality Assurance activities while aligning with compliance protocols.

| Field | Value |
|-------|-------|
| Profile | Service |
| PSG Label | Compliance Officer GPM |
| PSG API Name | `Compliance_Officer_GPM` |
| Permission Sets | View All Read Only, SSO_enabled |

## Product Support & Clinical Product

### Clinical Product Specialist

Designed to provide CPS agents with proper access and layout across CRM objects (Account, Contact, Opportunity, Training, etc.) aligned with international security standards.

| Field | Value |
|-------|-------|
| Profile | Service |
| PSL | Health Cloud Platform |
| PSG Label | Clinical Product Specialist |
| PSG API Name | `Clinical_Product_Specialist` |
| Role | Clinical Product Specialist |
| Permission Sets | Product Support - Core Access, Health Cloud Foundation, SSO Enabled, Omnistudio User, DocuSign Sender (not part of PSG), DocuSign User (not part of PSG) |

### Clinical Product Support Manager

Managers overseeing the CPS Agents.

| Field | Value |
|-------|-------|
| Profile | Service |
| PSL | Health Cloud Platform |
| PSG Label | Clinical Product Support Manager |
| PSG API Name | `Clinical_Product_Support_Manager` |
| Role | Clinical Product Support Manager |
| Permission Sets | Product Support - Core Access, View Survey, Health Cloud Foundation, SSO_enabled, Omnistudio User, DocuSign Sender (not part of PSG), DocuSign User (not part of PSG) |

### Product Support Agent

Product Support Agent would be supporting Product Inquiries and Troubleshoot them.

| Field | Value |
|-------|-------|
| Profile | Service |
| PSL | Health Cloud Platform |
| PSG Label | Product Support Agent |
| PSG API Name | `Product_Support_Agent` |
| Permission Sets | Product Support - Core Access, Health Cloud Foundation, SSO_enabled |

### Product Support Manager

Manager overseeing the Product Support Agents.

| Field | Value |
|-------|-------|
| Profile | Service |
| PSL | Health Cloud Platform |
| PSG Label | Product Support Manager |
| PSG API Name | `Product_Support_Manager` |
| Permission Sets | Product Support - Core Access, View Survey, Edit Templete, Health Cloud Foundation, SSO_enabled |

### Product Support Vendor

Vendor Team member on the Product Support.

| Field | Value |
|-------|-------|
| Profile | Service |
| PSL | Health Cloud Platform |
| PSG Label | Product Support Vendor |
| PSG API Name | `Product_Support_Vendor` |
| Permission Sets | Product Support - Core Access, Health Cloud Foundation, SSO_enabled |

## Customer Care

### Customer Care Agent

Customer Care Agent

| Field | Value |
|-------|-------|
| Profile | Service |
| PSG Label | Customer Care Agent |
| PSG API Name | `Customer_Care_Agent` |
| Permission Sets | Customer Care - Core Access, Health Cloud Foundation, SSO_enabled |

### Customer Care Hybrid

Customer Care Hybrid Agent

| Field | Value |
|-------|-------|
| Profile | Service |
| PSG Label | Customer Care Hybrid |
| PSG API Name | `Customer_Care_Hybrid` |
| Permission Sets | Customer Care - Core Access, Health Cloud Foundation, SSO_enabled |

### Customer Care Manager

Customer Care Manager

| Field | Value |
|-------|-------|
| Profile | Service |
| PSG Label | Customer Care Manager |
| PSG API Name | `Customer_Care_Manager` |
| Permission Sets | Customer Care - Core Access, View Survey, Edit Templete, Health Cloud Foundation, SSO_enabled |

## Inside Sales

### Inside Sales Rep

Inside Sales Representatives at Insulet are a key persona within the NextGen CRM program, primarily focusing on nurturing potential consumers to get them onto Insulet products

| Field | Value |
|-------|-------|
| Profile | Sales |
| PSL | Health Cloud Platform |
| PSG Label | Inside Sales Rep |
| PSG API Name | `Inside_Sales_Rep` |
| Role | Inside Sales Rep |
| Permission Sets | Inside Sales - Core Access, Omnistudio User, Omnistudio Standard User, Manage Reports and List View, Health Cloud Foundation, SSO_enabled, AC_CallRecording |

### Inside Sales Manager

Inside Sales Managers, or Inside Sales Leaders, are a key persona within Insulet's NextGen CRM program, primarily focusing on managing the performance and operations of their Inside Sales teams

| Field | Value |
|-------|-------|
| Profile | Sales |
| PSL | Health Cloud Platform |
| PSG Label | Inside Sales Manager |
| PSG API Name | `Inside_Sales_Manager` |
| Role | Inside Sales Manager |
| Permission Sets | Inside Sales-Manager Access, Omnistudio User, Omnistudio Standard User, Manage Reports and List View, Health Cloud Foundation, SSO_enabled, AC_CallRecording, Manage Report Access |

### Inside Sales Quality Specialist

Inside Sales Quality Specialists are a key persona within Insulet's NextGen CRM program, primarily focusing on assessing and improving the quality and compliance of Inside Sales interactions.

| Field | Value |
|-------|-------|
| Profile | Sales |
| PSL | Health Cloud Platform |
| PSG Label | Inside Sales Quality Specialist |
| PSG API Name | `Inside_Sales_Quality_Specialist` |
| Role | Inside Sales Quality Specialist |
| Permission Sets | Inside Sales-Quality Specialist Access, Omnistudio User, Omnistudio Standard User, Manage Reports and List View, Health Cloud Foundation, SSO_enabled, AC_CallRecording |

## Sales, Market & Marketing

### Market Access

The Market Access persona is a key internal Insulet team member who primarily uses the NextGen CRM to access and analyze data

| Field | Value |
|-------|-------|
| Profile | Sales |
| PSG Label | Market Access |
| PSG API Name | `Market_Access` |
| Role | Market Access |
| Permission Sets | Marketing - Core Access, SSO_enabled, Health Cloud Foundation, Market - Core Access, Manage Reports and List View, Market Access Muted, Omnistudio User, Omnistudio Standard User |

### Marketing

An internal Insulet team member responsible for driving awareness, engagement, and acquisition/retention for both consumers and healthcare providers

| Field | Value |
|-------|-------|
| Profile | Marketing |
| PSG Label | Marketing |
| PSG API Name | `Marketing` |
| Permission Sets | Marketing - Core Access, SSO_enabled |

### Field Sales (TM/DSM)

Internal Insulet team members, including Territory Managers (TMs) and District Sales Managers (DSMs), who are key to driving sales and nurturing partnerships with healthcare providers.

| Field | Value |
|-------|-------|
| Profile | Sales |
| PSL | Health Cloud Platform |
| PSG Label | Field Sales TM DSM |
| PSG API Name | `Field_Sales_TM_DSM` |
| Role | Fields Sales (TM/DSM) |
| Permission Sets | Field Sales - Core Access, Field Sales - Edit, Omnistudio User, Omnistudio Standard User, Health Cloud Foundation, SSO_enabled, AC_CallRecording, Docusign User Custom(not part of PSG), DocuSign Sender (not part of PSG) |

### Field Sales (GM/RBD)

Internal Insulet team members, including General Managers (GMs) and Regional Business Directors (RBDs), who drive sales and manage provider relationships.

| Field | Value |
|-------|-------|
| Profile | Sales |
| PSL | Health Cloud Platform |
| PSG Label | Field Sales GM RBD |
| PSG API Name | `Field_Sales_GM_RBD` |
| Role | Field Sales (GM/RBD) |
| Permission Sets | Field Sales - Core Access, Health Cloud Foundation, Omnistudio User, Omnistudio Standard User, SSO_enabled, AC_CallRecording |

### Commercial Sales

Internal Insulet team members who support the sales functions and manage data within the NextGen CRM.

| Field | Value |
|-------|-------|
| Profile | Sales |
| PSL | Health Cloud Platform |
| PSG Label | Commercial Sales |
| PSG API Name | `Commercial_Sales` |
| Permission Sets | Commercial Sales - Core Access, Health Cloud Foundation, Omnistudio User, Omnistudio Standard User, Manage Reports and List View, SSO_enabled |

### Sales Ops Admin

Permission Set Group for Sales Ops Users (aka Provider Management)

| Field | Value |
|-------|-------|
| Profile | Sales |
| PSG Label | Sales Ops |
| PSG API Name | `Sales_Ops` |
| Role | Sales Ops |
| Permission Sets | Sales Ops - Core Access, SSO_enabled, Health Cloud Foundation, Manage Territories, Omnistudio User, Omnistudio Standard User, AC_CallRecording, Manage Report Access |

## Integration & External

### Integration Persona

This is base profile for Integration personas like Mulesoft Service user. API access only and will be supplemented with ASPN integration specific permission sets

| Field | Value |
|-------|-------|
| Profile | Integration API Only |
| PSL | Health Cloud Platform |
| PSG | — (profile + permission sets only) |
| Permission Sets | Integration Persona (Integration_Persona), Health Cloud Foundation, Manage Financial Assistance Program |

### External Trainer

External Trainer who conducts individual or group training for the consumers

| Field | Value |
|-------|-------|
| Profile | External Trainer |
| PSG Label | 3rd Party Trainers |
| PSG API Name | `Third_Party_Trainers` |
| Permission Sets | External Trainers, Composer Salesforce Community User, Industries Assessment (not part of PSG), OmniStudio Runtime for Communities (not part of PSG), Docusign User (not part of PSG), DocuSign Sender (not part of PSG) |

## Personas sharing a Permission Set Group

Multiple persona names can map to the same PSG. Use **Role** and business context to distinguish users.

- **`Clinical_Services_Manager`**: Field Clinical (a.k.a CSM), Clinical Training Specialist

