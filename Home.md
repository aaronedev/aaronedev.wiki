# Setup Guide: Fork This Profile

This wiki walks you through forking this GitHub Profile repository and configuring it for your own account.

## Summary

This profile utilizes:

- readme-scribe to render README.md from a template
- WakaTime for coding metrics integration
- GitHub Actions to automate every 3 hours (1:00, 4:00, 7:00 UTC)
- Custom Vercel deployments for GitHub stats badge generation

## Requirements

You will need:

- A GitHub account
- A WakaTime account (free at wakatime.com)
- Optional: Your own Vercel deployment of the GitHub stats (public ones will be fine as well)

## Setup in Steps

Follow these pages in order to complete the setup:

1. **[Getting Started](Getting-Started)** – Fork this repository and clone your fork
2. **[GitHub Secrets](GitHub-Secrets)** – Add the required tokens to your fork
3. **[Template Customization](Template-Customization)** – Update the template with your details
4. **[Testing Locally](Testing-Locally)** – (Optional) Render the README locally before pushing
5. **[Troubleshooting](Troubleshooting)** – Diagnose and fix common issues

## Resources

- Main repo: https://github.com/aaronedev/aaronedev
- readme-scribe: https://github.com/muesli/readme-scribe
- waka-readme-stats: https://github.com/anmol098/waka-readme-stats

## Questions

If you run into issues:

- Check [Troubleshooting](Troubleshooting)
- Open an Issue on your fork
- Look at the workflow logs in the Actions tab

---

**Don't commit secrets to the repo.** Always use GitHub Secrets.
