# Pinata Integration Service

Gateway provisioning and token management service for Bluesky private profiles using Pinata IPFS private gateways.

## Overview

This service handles:
- **Gateway Provisioning**: Create and manage per-user Pinata private gateways
- **Upload Token Generation**: Generate time-limited tokens for content uploads
- **Access Token Generation**: Generate access tokens for authorized content retrieval
- **Access Control**: Validate follower relationships before granting content access

## Architecture

```
┌─────────────┐
│   PDS       │ ◄─── Manages user credentials
└──────┬──────┘
       │
       ├─────► Pinata Integration Service
       │
┌──────▼──────┐
│   Pinata    │ ◄─── Private IPFS Gateways (per-user)
└─────────────┘
```

## Setup

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment

```bash
cp env.example .env
# Edit .env with your Pinata credentials
```

### 3. Run Development Server

```bash
npm run dev
```

The service will start on http://localhost:3000

## API Endpoints

### Health Check

```http
GET /health
```

Response:
```json
{
  "status": "ok",
  "service": "pinata-integration"
}
```

### Provision Gateway

```http
POST /provision-gateway
Content-Type: application/json

{
  "did": "did:plc:example123"
}
```

Response:
```json
{
  "gatewayUrl": "https://did:plc:example123.mypinata.cloud",
  "status": "active",
  "message": "Gateway provisioned successfully"
}
```

### Generate Upload Token

```http
POST /generate-upload-token
Content-Type: application/json

{
  "did": "did:plc:example123"
}
```

Response:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresAt": "2024-11-02T12:00:00.000Z"
}
```

### Generate Access Token

```http
POST /generate-access-token
Content-Type: application/json

{
  "ownerDid": "did:plc:owner123",
  "requesterDid": "did:plc:requester456",
  "contentCid": "bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi"
}
```

Response:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresAt": "2024-11-02T12:00:00.000Z"
}
```

## Development

### Build TypeScript

```bash
npm run build
```

### Watch Mode

```bash
npm run watch
```

### Production

```bash
npm run build
npm start
```

## Integration with PDS

This service is designed to be called by the PDS layer. The PDS:

1. Stores encrypted Pinata credentials per user
2. Calls this service to provision gateways for new private profiles
3. Generates upload tokens when users need to upload private content
4. Generates access tokens after validating follower relationships

## Security Considerations

- All tokens are time-limited (default: 1 hour)
- Access tokens require follower relationship validation
- API keys stored encrypted in PDS, never exposed to client
- Rate limiting should be implemented in production
- HTTPS required in production

## Future Enhancements

- [ ] Implement actual Pinata SDK integration
- [ ] Add JWT signing/verification
- [ ] Implement access control validation
- [ ] Add rate limiting
- [ ] Add request logging
- [ ] Add metrics and monitoring
- [ ] Implement gateway cleanup for deleted accounts

## License

MIT

