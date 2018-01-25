The operations supported by the API are described below, along with the routes for 
the available resources. Check the [API Reference]() for more information.

#### Organizations

- Create organization
- Update organization data
- List organizations (filters: `taxId`, `tradeName` or `legalName`)
- Get organization by code (unique)

```
/api/v1/organizations
/api/v1/organizations/{organizationCode}
```

#### Organization departments

- Add a department to an organization
- Remove a department from an organization
- List departments of an organization

```
/api/v1/organizations/{organizationCode}/departments
/api/v1/organizations/{organizationCode}/departments/{departmentId}
```

There must be only one department of each type in an organization.
The `departmentId` identifies a unique entry in departments catalog and
also a unique entry in the list of departments of an organization.

#### Organization macroprocesses

- Add a macroprocess to a department of an organization
- Remove a macroprocess from a department of an organization
- List macroprocesses of an organization (filters: `departmentId`)

```
/api/v1/organizations/{organizationCode}/macroprocesses
/api/v1/organizations/{organizationCode}/macroprocesses/{macroprocessInstanceId}
```

The same macroprocess may exist in different departments of an organization.
The second route above is designed to get or update exactly one macroprocess
identified by an instance id. Do not confuse the instance id with the 
`macroprocessId`.

#### Organization processes

- Add a process to a macroprocess of an organization
- Remove a process from a macroprocess of an organization
- List processes of an organization (filters: `macroprocessId`, `processId`, `informationServiceId`)

```
/api/v1/organizations/{organizationCode}/processes
/api/v1/organizations/{organizationCode}/processes/{processAllocationId}
```

The same process may exist in different macroprocesses of an organization.
The second route above is designed to get or update exactly one process
identified by an instance id. Do not confuse the instance id with the 
`processId`.

#### Organization information services

- Add an information service to a process of an organization
- Remove an information service from a process of an organization
- List information services of an organization (filters: `processId`, `informationServiceId`, `informationAssetId`)

```
/api/v1/organizations/{organizationCode}/informationServices
/api/v1/organizations/{organizationCode}/informationServices/{serviceInstanceId}
```

The same information service may support different processes of an organization.
The second route above is designed to get or update exactly one information
service identified by an instance id. Do not confuse the instance id with the 
`informationServiceId`.

#### Organization information assets

- Add an information asset to an information service of an organization
- Remove an information asset from an information service of an organization
- List information assets of an organization (filters: `informationServiceId`, `informationAssetId`)

```
/api/v1/organizations/{organizationCode}/informationAssets
/api/v1/organizations/{organizationCode}/informationAssets/{assetInstanceId}
```

The same information asset may support different information services of an 
organization. For each service it supports it is assigned a different instance
id. The instance id doesn't mean the asset supports exclusively a single
information service, as it can be shared.

The second route above is designed to get or update exactly one information 
asset identified by an instance id. Do not confuse the instance id with the 
`informationAssetId`.

#### System users

- Add user
- Update user data
- Activate user
- Block user
- List users

```
/api/v1/management/users
/api/v1/management/users/{userId}
```

#### System user roles

A user role defines the scope of actions a user can perform in the system.

- Add a user role to the system
- Remove a user role from the system
- List user roles

```
/api/v1/management/userRoles
/api/v1/management/userRoles/{userRoleId}
```

#### System users' roles

The roles assigned to users.

- Add a role to a user
- Remove a role from a user
- List roles of a user

```
/api/v1/management/users/{userId}/roles
/api/v1/management/users/{userId}/roles/{userRoleId}
```

#### System user organizations

A user can be allowed to access data from selected organizations.
This control is done associating organizations to users in order to grant access.
Also, this is only effective if the user has the role `OrganizationConstraint`.

- Add organization to user
- Remove organization from user

```
/api/v1/management/users/{userId}/organizations
/api/v1/management/users/{userId}/organizations/{organizationCode}
```