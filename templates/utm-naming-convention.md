# UTM naming convention

Use lowercase, hyphens instead of spaces, and the same values every time.

| Parameter | Format | Example |
|---|---|---|
| utm_source | platform | google, facebook, instagram |
| utm_medium | channel type | cpc, paid-social, email |
| utm_campaign | objective-service-location | leads-airport-transfer-nyc |
| utm_content | ad or creative id | video-01, carousel-02 |
| utm_term | keyword (Search only) | {keyword} |

## Notes

- Google Ads auto-tagging (gclid) stays on. Add UTMs through the tracking template or final URL suffix.
- For Meta, use URL parameters at ad level with dynamic values such as {{campaign.name}}.
- Keep a shared sheet of every campaign value so reports group cleanly.
