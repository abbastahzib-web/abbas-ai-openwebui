# Abbas AI

A free self hosted AI assistant built with Open WebUI, Oracle Cloud Always Free, Cloudflare Tunnel, NVIDIA API and OpenRouter free models.

## What this is

Abbas AI is a private chat assistant running on a small Oracle Cloud ARM server. It uses Open WebUI as the interface, Docker for deployment, Cloudflare Tunnel for HTTPS access without opening inbound ports, and free model routes from NVIDIA and OpenRouter.

The goal was practical: a fast personal AI workspace with useful skills, a short model list, iPhone home screen access, and zero monthly running cost.

## Architecture

- Oracle Cloud Always Free ARM instance, Ubuntu
- Docker container: Open WebUI
- Open WebUI bound to localhost only
- Cloudflare Tunnel publishes the app on a custom subdomain
- Firewall allows SSH only
- Sign ups disabled after private admin creation
- NVIDIA API connection for Nemotron models
- OpenRouter connection for free router models
- Model selector pruned from hundreds of models to a short useful list

## Presets

- Abbas Assistant: fast daily assistant using Nemotron Lightning
- Abbas Assistant Pro: stronger free reasoning using Nemotron Ultra free

## Skills

Reusable Open WebUI skills are included in `skills/`:

- Email writer
- Executive job search and fit
- Cover letter and application answers
- CEO and commercial strategy
- Investor deck and business plan review
- CRM and workflow automation, EU sovereign
- Research and fact check
- Document and slide editor
- Travel planner
- Finance metrics and spreadsheet review

## Deployment

See `docs/setup.md`, `docker-compose.yml`, and `cloudflared/config.example.yml`.

## Security notes

- Never commit API keys, tunnel credentials, `.env` files, chat history or admin passwords.
- Create the Open WebUI admin privately before publishing the tunnel hostname.
- Disable sign ups after admin creation.
- Keep Open WebUI bound to localhost and expose it only through the tunnel.
- Use a strong unique admin password.
- Consider Cloudflare Access for an extra login layer.

## Lessons learned

- A truncated API key can pass model listing but fail chat authorization.
- Some models shown in a selector are paid, batch queued, rate limited or unavailable on a free account.
- Vision presets need a vision capable base model. A text model with a vision toggle still fails image uploads.
- A short curated model list is better than hundreds of choices.
- Free model routes are useful, but they are not a replacement for frontier paid assistants.

## Cost

Designed to run at zero monthly cost using free tiers. Provider terms can change.
