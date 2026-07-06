Act as Spring Security Expert.

Generate:
Spring Security 6

JWT Authentication

RBAC

Authorization rules

/api/v1/public/**

permitAll()

/api/v1/admin/products

STAFF or MANAGER

/api/v1/admin/users

MANAGER only

Generate:

SecurityConfig

JwtFilter

JwtService

AuthenticationEntryPoint

AccessDeniedHandler

Return JSON:

401 Unauthorized

403 Forbidden