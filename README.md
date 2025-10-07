# MultiversX dApp – SJA/Underlag/Controll (IPFS + Email serverless)

## Flux
1) User completează formularul → browser generează PDF (branding).
2) PDF este încărcat pe IPFS (Pinata) via `/api/pin` (token ținut în serverless, nu în browser).
3) `/api/send-email` trimite email clientului cu PDF atașat + link IPFS.
4) (opțional) `/api/mvx-register` pregătește payloadul pentru contract; semnarea reală se face în frontend cu wallet.

## Deploy pe Vercel
- Setează env vars: SMTP_*, EMAIL_FROM, PINATA_JWT, (opțional) IPFS_GATEWAY, BRAND_NAME, BRAND_LOGO_URL, MVX_CONTRACT_ADDRESS.
- Accesează: `/forms/sja`, `/forms/underlag`, `/forms/controll`.

## Notă
- Serverless nu deține chei private; tranzacțiile on-chain se semnează în frontend cu wallet (integrarea sdk-dapp se face ulterior).
