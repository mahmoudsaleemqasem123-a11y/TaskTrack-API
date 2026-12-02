## Assignment #3 – VPS Deployment Notes & Challenges

### Challenges Faced & Solutions
1. **Recommended VPS Provider Accessibility (`run.claw.cloud`):**
   - **Challenge:** The recommended provider (`https://run.claw.cloud/`) was inaccessible due to regional network/connectivity restrictions.
   - **Solution:** Switched to an alternative cloud Linux environment (**iximiuz Labs – Docker Playground**), which provides an instant Linux VM pre-configured with Docker and Git.

2. **Public IP & External Port Publishing Limitation:**
   - **Challenge:** Ephemeral playground VMs do not assign a permanent public static IP address, and external port publishing was unavailable in the active session.
   - **Solution:** Verified container health (`healthy` status via `docker ps`) and tested the live API directly inside the VPS terminal using `curl -i http://localhost:3000/health`, confirming an `HTTP/1.1 200 OK` JSON response.
