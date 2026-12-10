# VG Infotec Agent Skills

Public workflows for retrieving VG Infotec service information, integrating its read-only interfaces and finding the consultation handoff. The skills use only the public catalogue. They do not access customer systems, execute bookings or require credentials.

## Skills

| Skill | Example request |
| --- | --- |
| vg-infotec-discover-services | Find relevant services for making an existing ERP accessible to AI agents. |
| vg-infotec-integrate-public-api | Find the supported REST API, MCP and A2A interfaces and how to use them. |
| vg-infotec-consultation | Find the public consultation link when requested by the user. |

## Installation

After this repository has been published on GitHub, use `npx skills add OWNER/agent-skills`, replacing `OWNER` with the actual GitHub organization or account. Review the skill contents before installation. Use the supported agent's normal permission controls.

## Verification and documentation

- [Public skill index](https://vginfotec.com/.well-known/agent-skills/index.json)
- [Developer documentation](https://vginfotec.com/developers/)
- [Public access policy](https://vginfotec.com/auth.md)
- [API catalogue](https://vginfotec.com/.well-known/api-catalog) (available after V5.3 deployment)
- [Support and contact](https://vginfotec.com/contact/)

The skill files match the website's discovery index. Update the website versions and their integrity digests whenever these files change. No secrets, server source or private data are included. The repository owner should select a license before publication.
