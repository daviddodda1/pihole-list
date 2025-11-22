# Pi-hole Social Media Blocklist

A curated blocklist for Pi-hole to block popular social media platforms.

## Blocked Platforms

- **Facebook** - Including Messenger and related CDN domains
- **Instagram** - Including CDN and API domains
- **Reddit** - Including media hosting and subdomain variants

## Installation

### Using Pi-hole Web Interface

1. Log into your Pi-hole admin panel
2. Navigate to **Group Management** → **Adlists**
3. Add the raw URL of `social-media-blocklist.txt` from this repository
4. Click **Update Gravity** to apply the blocklist

### Manual Installation

```bash
# Add the blocklist URL to your adlists
sudo nano /etc/pihole/adlists.list

# Add this line (replace with your actual raw URL):
# https://raw.githubusercontent.com/YOUR-USERNAME/pihole-list/main/social-media-blocklist.txt

# Update gravity
pihole -g
```

## Domains Blocked

The blocklist includes:
- Main domains (facebook.com, instagram.com, reddit.com)
- Mobile variants (m.facebook.com, m.instagram.com, etc.)
- CDN domains (fbcdn.net, igcdn.com, redditmedia.com)
- API endpoints
- Related services (messenger.com, redd.it, etc.)

## Notes

- This blocklist will prevent access to these social media platforms across all devices on your network
- Some third-party websites using Facebook/Instagram embeds may be affected
- You can whitelist specific domains in Pi-hole if needed

## License

This blocklist is provided as-is for personal use.
