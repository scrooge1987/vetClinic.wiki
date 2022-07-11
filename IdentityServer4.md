## 1. What is IdentityServer4? 
IdentityServer4 is an OpenID Connect and OAuth 2.0 framework for ASP.NET Core.
It provides infrastructure(tables in database) that deal with users' identity, roles, authentication, etc. (UserIdentity, Roles, Scopes). 

## 2. What are OAuth and OpenID Connect?
**OAuth 2.0** which stands for “Open Authorization”, is a standard designed to allow a website or application to access resources hosted by other web apps on behalf of a user. OAuth 2.0 provides consented access and restricts actions of what the client app can perform on resources on behalf of the user, without ever sharing the user's credentials.

**OpenID Connect 1.0** is a simple identity layer on top of the OAuth 2.0 protocol. It allows Clients to verify the identity of the End-User based on the authentication performed by an Authorization Server, as well as to obtain basic profile information about the End-User in an interoperable and REST-like manner.

**Authentication** - verifies who the user is.

**Authorization** determines what resources a user can access.

                            OAuth protocol flow

     +--------+                               +---------------+
     |        |--(A)- Authorization Request ->|   Resource    |
     |        |                               |     Owner     |
     |        |<-(B)-- Authorization Grant ---|               |
     |        |                               +---------------+
     |        |
     |        |                               +---------------+
     |        |--(C)-- Authorization Grant -->| Authorization |
     | Client |                               |     Server    |
     |        |<-(D)----- Access Token -------|               |
     |        |                               +---------------+
     |        |                                    ↑     |
     |        |                 Token verification |     | Token verification
     |        |                      request       |     |      response
     |        |                                    |     ↓
     |        |                               +---------------+
     |        |--(E)----- Access Token ------>|    Resource   |
     |        |                               |     Server    |
     |        |<-(F)--- Protected Resource ---|               |
     +--------+                               +---------------+


## 3. Project structure with IdentityServer4
Before we dive into IdentityServer4 configuration, let's examine the project's structure. Authorization server we are going to build with the IdentityServer4 framework is just an ASP.NET Core application with installed IdentityServer4 nuget-package, and authorization flow, data store(operational, configurational), clients, and resources configured. 
![image](https://user-images.githubusercontent.com/59698344/178159963-6d777367-3650-4e4c-ae7f-2a2439e3510d.png)
- [Migrations](https://github.com/YuraRov/vetClinic/tree/master/IdentityServer/Migrations)- EntityFramework Core migrations for database where operational and configurational data is stored. In our case, only operational data is persisted in db, configurational one is in-memory.
- [ServicesInstaller](https://github.com/YuraRov/vetClinic/blob/master/IdentityServer/ServiceExtensions/ServicesInstaller.cs)- static class with extension methods that add necessary services to DI container  
- [ProfileService](https://github.com/YuraRov/vetClinic/blob/master/IdentityServer/Services/ProfileService.cs)- implements IProfileService interface exported from IdentityServer4 library. Determines what data about a user is displayed in tokens and whether a user is active(not banned or deleted in our application).
- [Config](https://github.com/YuraRov/vetClinic/blob/master/IdentityServer/Config.cs)- static class with IdentityServer configurations

## 4. IdentityServer4 configuration
### 4.1. Clients, Api/Identity Resources, Scopes 
### 4.2. Configurational store (in memory)
### 4.3. Operational store (SQL Server)
### 4.4. Migrations to db
### 4.5. ProfileService

## 5. Secure web api with IdentityServer4

## 6. Requesting tokens
### 6.1 Request access tokens with credentials
### 6.2 Request access tokens using refresh token
### 6.3 Interceptors on client(Angular) 
