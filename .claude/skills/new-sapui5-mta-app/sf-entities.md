# SuccessFactors OData Entity Reference

Common SuccessFactors OData V2 entities that can be used in mock server metadata and mock data.

## How to Use

When the user specifies which SF entities their app needs, create:
1. EntityType definitions in `localService/sf/metadata.xml`
2. Mock data JSON files in `localService/sf/mockdata/{EntityName}.json`

The EntityType definitions should follow OData V2 EDMX format. The mock data JSON files should contain arrays of objects matching the entity properties.

## Common Entities

### PerPersonal (Personal Information)
```xml
<EntityType Name="PerPersonal">
    <Key>
        <PropertyRef Name="personIdExternal" />
    </Key>
    <Property Name="personIdExternal" Type="Edm.String" Nullable="false" />
    <Property Name="firstName" Type="Edm.String" Nullable="true" />
    <Property Name="lastName" Type="Edm.String" Nullable="true" />
    <Property Name="middleName" Type="Edm.String" Nullable="true" />
    <Property Name="gender" Type="Edm.String" Nullable="true" />
    <Property Name="dateOfBirth" Type="Edm.DateTime" Nullable="true" />
    <Property Name="nationality" Type="Edm.String" Nullable="true" />
    <Property Name="maritalStatus" Type="Edm.String" Nullable="true" />
</EntityType>
```

### PerEmail (Email Addresses)
```xml
<EntityType Name="PerEmail">
    <Key>
        <PropertyRef Name="personIdExternal" />
        <PropertyRef Name="emailType" />
    </Key>
    <Property Name="personIdExternal" Type="Edm.String" Nullable="false" />
    <Property Name="emailType" Type="Edm.String" Nullable="false" />
    <Property Name="emailAddress" Type="Edm.String" Nullable="true" />
    <Property Name="isPrimary" Type="Edm.Boolean" Nullable="true" />
</EntityType>
```

### PerPhone (Phone Numbers)
```xml
<EntityType Name="PerPhone">
    <Key>
        <PropertyRef Name="personIdExternal" />
        <PropertyRef Name="phoneType" />
    </Key>
    <Property Name="personIdExternal" Type="Edm.String" Nullable="false" />
    <Property Name="phoneType" Type="Edm.String" Nullable="false" />
    <Property Name="phoneNumber" Type="Edm.String" Nullable="true" />
    <Property Name="countryCode" Type="Edm.String" Nullable="true" />
    <Property Name="isPrimary" Type="Edm.Boolean" Nullable="true" />
</EntityType>
```

### EmpEmployment (Employment Record)
```xml
<EntityType Name="EmpEmployment">
    <Key>
        <PropertyRef Name="personIdExternal" />
        <PropertyRef Name="userId" />
    </Key>
    <Property Name="personIdExternal" Type="Edm.String" Nullable="false" />
    <Property Name="userId" Type="Edm.String" Nullable="false" />
    <Property Name="startDate" Type="Edm.DateTime" Nullable="true" />
    <Property Name="endDate" Type="Edm.DateTime" Nullable="true" />
    <Property Name="seniorityDate" Type="Edm.DateTime" Nullable="true" />
    <Property Name="originalStartDate" Type="Edm.DateTime" Nullable="true" />
    <Property Name="isContingentWorker" Type="Edm.Boolean" Nullable="true" />
</EntityType>
```

### EmpJob (Job Information)
```xml
<EntityType Name="EmpJob">
    <Key>
        <PropertyRef Name="userId" />
        <PropertyRef Name="startDate" />
    </Key>
    <Property Name="userId" Type="Edm.String" Nullable="false" />
    <Property Name="startDate" Type="Edm.DateTime" Nullable="false" />
    <Property Name="endDate" Type="Edm.DateTime" Nullable="true" />
    <Property Name="company" Type="Edm.String" Nullable="true" />
    <Property Name="department" Type="Edm.String" Nullable="true" />
    <Property Name="division" Type="Edm.String" Nullable="true" />
    <Property Name="jobCode" Type="Edm.String" Nullable="true" />
    <Property Name="jobTitle" Type="Edm.String" Nullable="true" />
    <Property Name="position" Type="Edm.String" Nullable="true" />
    <Property Name="location" Type="Edm.String" Nullable="true" />
    <Property Name="managerId" Type="Edm.String" Nullable="true" />
    <Property Name="employeeClass" Type="Edm.String" Nullable="true" />
    <Property Name="payGrade" Type="Edm.String" Nullable="true" />
    <Property Name="employmentType" Type="Edm.String" Nullable="true" />
    <Property Name="costCenter" Type="Edm.String" Nullable="true" />
</EntityType>
```

### EmpCompensation (Compensation)
```xml
<EntityType Name="EmpCompensation">
    <Key>
        <PropertyRef Name="userId" />
        <PropertyRef Name="startDate" />
    </Key>
    <Property Name="userId" Type="Edm.String" Nullable="false" />
    <Property Name="startDate" Type="Edm.DateTime" Nullable="false" />
    <Property Name="endDate" Type="Edm.DateTime" Nullable="true" />
    <Property Name="payGroup" Type="Edm.String" Nullable="true" />
    <Property Name="payrollId" Type="Edm.String" Nullable="true" />
    <Property Name="payType" Type="Edm.String" Nullable="true" />
    <Property Name="salary" Type="Edm.Decimal" Nullable="true" />
    <Property Name="currencyCode" Type="Edm.String" Nullable="true" />
</EntityType>
```

### PerPersonRelationship (Dependents / Emergency Contacts)
```xml
<EntityType Name="PerPersonRelationship">
    <Key>
        <PropertyRef Name="personIdExternal" />
        <PropertyRef Name="relatedPersonIdExternal" />
        <PropertyRef Name="relationshipType" />
        <PropertyRef Name="startDate" />
    </Key>
    <Property Name="personIdExternal" Type="Edm.String" Nullable="false" />
    <Property Name="relatedPersonIdExternal" Type="Edm.String" Nullable="false" />
    <Property Name="relationshipType" Type="Edm.String" Nullable="false" />
    <Property Name="startDate" Type="Edm.DateTime" Nullable="false" />
    <Property Name="endDate" Type="Edm.DateTime" Nullable="true" />
    <Property Name="firstName" Type="Edm.String" Nullable="true" />
    <Property Name="lastName" Type="Edm.String" Nullable="true" />
    <Property Name="isEmergencyContact" Type="Edm.Boolean" Nullable="true" />
</EntityType>
```

### EmployeeTime (Leave / Time Off Requests)
```xml
<EntityType Name="EmployeeTime">
    <Key>
        <PropertyRef Name="externalCode" />
    </Key>
    <Property Name="externalCode" Type="Edm.String" Nullable="false" />
    <Property Name="userId" Type="Edm.String" Nullable="true" />
    <Property Name="timeType" Type="Edm.String" Nullable="true" />
    <Property Name="startDate" Type="Edm.DateTime" Nullable="true" />
    <Property Name="startTime" Type="Edm.Time" Nullable="true" />
    <Property Name="endDate" Type="Edm.DateTime" Nullable="true" />
    <Property Name="endTime" Type="Edm.Time" Nullable="true" />
    <Property Name="quantityInDays" Type="Edm.Decimal" Nullable="true" />
    <Property Name="quantityInHours" Type="Edm.Decimal" Nullable="true" />
    <Property Name="approvalStatus" Type="Edm.String" Nullable="true" />
    <Property Name="comment" Type="Edm.String" Nullable="true" />
</EntityType>
```

### TimeAccount (Leave Balances)
```xml
<EntityType Name="TimeAccount">
    <Key>
        <PropertyRef Name="externalCode" />
    </Key>
    <Property Name="externalCode" Type="Edm.String" Nullable="false" />
    <Property Name="userId" Type="Edm.String" Nullable="true" />
    <Property Name="timeAccountType" Type="Edm.String" Nullable="true" />
    <Property Name="bookingStartDate" Type="Edm.DateTime" Nullable="true" />
    <Property Name="bookingEndDate" Type="Edm.DateTime" Nullable="true" />
    <Property Name="balance" Type="Edm.Decimal" Nullable="true" />
    <Property Name="unit" Type="Edm.String" Nullable="true" />
</EntityType>
```

### FOCompany (Company / Legal Entity)
```xml
<EntityType Name="FOCompany">
    <Key>
        <PropertyRef Name="externalCode" />
        <PropertyRef Name="startDate" />
    </Key>
    <Property Name="externalCode" Type="Edm.String" Nullable="false" />
    <Property Name="startDate" Type="Edm.DateTime" Nullable="false" />
    <Property Name="endDate" Type="Edm.DateTime" Nullable="true" />
    <Property Name="name" Type="Edm.String" Nullable="true" />
    <Property Name="country" Type="Edm.String" Nullable="true" />
    <Property Name="currency" Type="Edm.String" Nullable="true" />
    <Property Name="defaultPayGroup" Type="Edm.String" Nullable="true" />
</EntityType>
```

### FODepartment (Department)
```xml
<EntityType Name="FODepartment">
    <Key>
        <PropertyRef Name="externalCode" />
        <PropertyRef Name="startDate" />
    </Key>
    <Property Name="externalCode" Type="Edm.String" Nullable="false" />
    <Property Name="startDate" Type="Edm.DateTime" Nullable="false" />
    <Property Name="endDate" Type="Edm.DateTime" Nullable="true" />
    <Property Name="name" Type="Edm.String" Nullable="true" />
    <Property Name="description" Type="Edm.String" Nullable="true" />
    <Property Name="headOfUnit" Type="Edm.String" Nullable="true" />
    <Property Name="costCenter" Type="Edm.String" Nullable="true" />
    <Property Name="parent" Type="Edm.String" Nullable="true" />
</EntityType>
```

### FOLocation (Location / Office)
```xml
<EntityType Name="FOLocation">
    <Key>
        <PropertyRef Name="externalCode" />
        <PropertyRef Name="startDate" />
    </Key>
    <Property Name="externalCode" Type="Edm.String" Nullable="false" />
    <Property Name="startDate" Type="Edm.DateTime" Nullable="false" />
    <Property Name="endDate" Type="Edm.DateTime" Nullable="true" />
    <Property Name="name" Type="Edm.String" Nullable="true" />
    <Property Name="addressLine1" Type="Edm.String" Nullable="true" />
    <Property Name="city" Type="Edm.String" Nullable="true" />
    <Property Name="state" Type="Edm.String" Nullable="true" />
    <Property Name="country" Type="Edm.String" Nullable="true" />
    <Property Name="zipCode" Type="Edm.String" Nullable="true" />
</EntityType>
```

### Position
```xml
<EntityType Name="Position">
    <Key>
        <PropertyRef Name="code" />
        <PropertyRef Name="effectiveStartDate" />
    </Key>
    <Property Name="code" Type="Edm.String" Nullable="false" />
    <Property Name="effectiveStartDate" Type="Edm.DateTime" Nullable="false" />
    <Property Name="effectiveEndDate" Type="Edm.DateTime" Nullable="true" />
    <Property Name="positionTitle" Type="Edm.String" Nullable="true" />
    <Property Name="jobCode" Type="Edm.String" Nullable="true" />
    <Property Name="department" Type="Edm.String" Nullable="true" />
    <Property Name="company" Type="Edm.String" Nullable="true" />
    <Property Name="location" Type="Edm.String" Nullable="true" />
    <Property Name="vacant" Type="Edm.Boolean" Nullable="true" />
</EntityType>
```

## Mock Data Generation Guidelines

When generating mock data:
- Use realistic South African employee names and data (ZAR currency, ZA country codes, SA cities)
- DateTime values in OData V2 format: `/Date(1672531200000)/` (epoch milliseconds)
- Generate 5-10 records per entity
- Ensure referential integrity (e.g. userId values should be consistent across entities)
- Use consistent employee IDs like "EMP001", "EMP002", etc.
- Use status values that make sense for the entity (e.g. "Active", "Inactive", "Approved", "Pending")
