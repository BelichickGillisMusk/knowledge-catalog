# NorCal clean header + Library handoff

Apply on repo: `BelichickGillisMusk/norcal-squarespace-updates`

## What changed
- Clean primary header: Home · Services · Pricing · Areas · **Library** · Blog · FAQ · Contact · Call
- Library dropdown: Overview, Glossary, Video, Audio
- New pages: `/library`, `/glossary`, `/video`, `/audio`
- Hamburger only below 700px (so ~676px blog portal shows real links)
- Worker no longer redirects `/glossary` → FAQ

## Apply
```bash
cd norcal-squarespace-updates
git am ../norcal-clean-header-library.patch
# or: git apply ../norcal-clean-header-library.patch
node scripts/site-lock/validate.mjs
# then deploy Worker per repo deploy docs
```

Video/Audio pages have embed placeholders — paste Bryan’s media URLs when ready.
