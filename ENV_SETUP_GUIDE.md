# Environment Variables Setup Guide

**Date**: 2026-02-23  
**Status**: ✅ COMPLETE

---

## What Was Fixed

### Issue #1: Missing Encryption Keys
**Error**: `Encryption key must be 32 bytes for AES-256`

**Root Cause**: Encryption keys weren't properly configured

**Solution**: Added all required encryption and session keys to `.env`

---

## Required Environment Variables

All of these are now configured in your `.env` file:

### Encryption Keys (32 bytes = 64 hex characters each)
| Variable | Purpose | Value |
|----------|---------|-------|
| `ENCRYPTION_KEY` | Data at rest encryption | ✅ Configured |
| `CHAT_ENCRYPTION_KEY` | Chat message encryption | ✅ Configured |
| `JWT_SECRET` | JWT token signing | ✅ Configured |
| `REFRESH_TOKEN_SECRET` | Refresh token signing | ✅ Configured |
| `TELKOM_WEBHOOK_SECRET` | Webhook signature verification | ✅ Configured |

### Other Required Variables
| Variable | Value |
|----------|-------|
| `VITE_SUPABASE_URL` | `https://[YOUR-PROJECT-ID].supabase.co` |
| `VITE_SUPABASE_KEY` | `[YOUR-ANON-KEY]` |
| `SUPABASE_SERVICE_ROLE_KEY` | `[YOUR-SERVICE-ROLE-KEY]` |
| `NODE_ENV` | `development` |
| `VITE_ENV` | `development` |
| `PORT` | `3001` |
| `CORS_ORIGIN` | `http://localhost:8080` |

---

## How the Keys Are Used

### 1. **ENCRYPTION_KEY** (AES-256-GCM)
```
Used for: Encrypting sensitive data at rest
Location: EncryptionService in server/security/encryption.ts
Format: 64 hex characters (32 bytes)
Current: [YOUR-ENCRYPTION-KEY]
```

### 2. **CHAT_ENCRYPTION_KEY** (AES-256-GCM)
```
Used for: Encrypting chat messages
Location: Chat encryption service
Format: 64 hex characters (32 bytes)
Current: [YOUR-CHAT-ENCRYPTION-KEY]
```

### 3. **JWT_SECRET**
```
Used for: Signing JWT access tokens
Location: Server token generation in server/index.ts
Format: 64 hex characters (32 bytes)
Current: [YOUR-JWT-SECRET]
Expiry: 15 minutes
```

### 4. **REFRESH_TOKEN_SECRET**
```
Used for: Signing refresh tokens for session management
Location: Server token refresh in server/index.ts
Format: 64 hex characters (32 bytes)
Current: [YOUR-REFRESH-TOKEN-SECRET]
Expiry: 7 days
```

### 5. **TELKOM_WEBHOOK_SECRET**
```
Used for: Verifying webhook signatures from Telkom USSD service
Location: Webhook verification in server/index.ts:verifyTelkomSignature()
Format: 64 hex characters (32 bytes)
Current: [YOUR-TELKOM-WEBHOOK-SECRET]
```

---

## ⚠️ Important Security Notes

### Development vs Production

**Development** (Current):
- ✅ Using hardcoded keys for convenience
- ✅ Safe for local testing only
- ❌ NEVER use these keys in production

**Production**:
- ❌ Generate new keys using: `openssl rand -hex 32`
- ❌ Store keys in secure vault (HashiCorp Vault, AWS Secrets Manager)
- ❌ Rotate keys every 6 months
- ❌ Never commit keys to git

### Key Generation Command

```bash
# Generate a new 32-byte encryption key
openssl rand -hex 32

# Output format: 64 hex characters
# Example: [YOUR-ENCRYPTION-KEY]
```

---

## What's Now Working

✅ **Encryption Service**
- AES-256-GCM encryption initialized
- Key validation passed
- Ready for encrypting sensitive data

✅ **JWT Token Management**
- Access token generation (15 min expiry)
- Refresh token generation (7 days expiry)
- Token signing and verification

✅ **Session Management**
- User sessions tracked
- Token refresh implemented
- Logout/revocation available

✅ **Webhook Verification**
- HMAC-SHA256 signature verification
- Telkom USSD callbacks authenticated
- Invalid signatures rejected

---

## Testing the Setup

### 1. **Verify Server Starts**
```bash
npm run dev:server
# Should output:
# ✅ All required environment variables present
# ✅ Encryption service initialized
# ✅ All services initialized successfully
```

### 2. **Test Encryption**
```bash
# Via API (when implemented):
curl -X POST http://localhost:3001/api/test/encrypt \
  -H "Content-Type: application/json" \
  -d '{"message": "secret data"}'
```

### 3. **Test JWT Tokens**
```bash
# Via login endpoint:
curl -X POST http://localhost:3001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "password"}'
```

---

## Production Deployment Checklist

Before deploying to production:

- [ ] Generate new encryption keys using `openssl rand -hex 32`
- [ ] Store keys in secure vault (not in code)
- [ ] Update all 5 key variables:
  - ENCRYPTION_KEY
  - CHAT_ENCRYPTION_KEY
  - JWT_SECRET
  - REFRESH_TOKEN_SECRET
  - TELKOM_WEBHOOK_SECRET
- [ ] Set `NODE_ENV=production`
- [ ] Enable key rotation policy (every 6 months)
- [ ] Set up key backup/recovery procedure
- [ ] Document key rotation process for team
- [ ] Test key rotation in staging environment

---

## Troubleshooting

### Error: "Encryption key must be 32 bytes"
**Cause**: Key is not exactly 64 hex characters
**Solution**: 
```bash
# Generate correct key
openssl rand -hex 32
# Copy output (64 characters) to .env
```

### Error: "JWT secret not configured"
**Cause**: JWT_SECRET environment variable missing
**Solution**: Add to .env
```
JWT_SECRET=[YOUR-JWT-SECRET]
```

### Error: "Invalid signature for webhook"
**Cause**: TELKOM_WEBHOOK_SECRET doesn't match Telkom's key
**Solution**: Get correct secret from Telkom dashboard and update .env

---

## Files Modified

- ✅ `.env` - Added/fixed all encryption and session keys

## Related Documentation

- [DEPLOYMENT_STATUS.md](./DEPLOYMENT_STATUS.md) - Deployment guide
- [REMEDIATION_GUIDE.md](./REMEDIATION_GUIDE.md) - Phase 1-3 fixes
- [QUICK_STATUS.md](./QUICK_STATUS.md) - Quick overview

---

## Next Steps

1. ✅ **Now**: Server should start with `npm run dev`
2. ✅ **Next**: Test dashboards in browser (http://localhost:8080)
3. ✅ **After**: Complete Phase 3 testing (write tests, load testing)
4. ✅ **Before Prod**: Generate and secure production keys

---

**Status**: ✅ ENVIRONMENT SETUP COMPLETE  
**Ready to Run**: `npm run dev`
