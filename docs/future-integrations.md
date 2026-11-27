# Future Integrations

These systems are outside the MVP scope but planned for future exploration.

---

# Planned Integrations

- AR smart glasses
- Project Sprite ecosystem
- SAGE AI assistant
- environmental sensors
- weather integration
- drone surveying
- offline AI recognition
- bird song recognition
- wearable devices
- ecological analytics

---

# Long-Term Concepts

Potential future concepts:
- live ecological overlays
- real-time habitat scanning
- AI ecological tutoring
- ecosystem change monitoring
- collaborative mapping
- conservation tracking

---

# Research Campaigns — Citizen Science Platform

**Proposed 2026-11-27; future development, not implemented.**

Enable scientific organizations to rapidly configure public discovery campaigns linked to iNaturalist projects. Researchers specify a question, expected species list, region, dates, sampling protocol, effort measures, eligibility, consent, and data needs. Provide reusable campaign templates, validation, preview and launch workflows; investigate supported project creation and management APIs first, with a guided manual project setup/link fallback where necessary. Preserve local-first encounters, explicit user-authorized sync and reconciliation from iNaturalist Integration V1.

## Participant experience
- Field guide and expected-species challenge list, with optional points for documented target species, protocol completion, unexpected discoveries and valid non-detection surveys. Do not penalize contradictory evidence or encourage duplicate submissions, disturbance or unsafe searches. Keep rewards voluntary and non-manipulative.
- Record effort, time, area, conditions and evidence where protocol permits. Record non-detections separately from organism observations; do not upload them as fabricated iNaturalist sightings.
- Suggest candidate taxa with calibrated uncertainty and supporting features; leave ambiguous records open. Do not use the expected list as a hard filter. Distinguish machine suggestions from human/community identification and retain revisions.

## Researcher and reviewer experience
- Review queue prioritizing uncertain, conflicting or incomplete observations, with suggested matches and evidence; preserve independent human review and iNaturalist community authority. Avoid anchoring reviewers on AI suggestions where blind review is useful. No bulk automated confirmations.
- Version and timestamp researchers' expected species and protocol before collection. Compare expected versus observed taxa, effort-adjusted detections, unexpected taxa, non-detections, spatial/temporal coverage, reviewer disagreement and missingness. Investigate sampling, detectability, participation, identification and incentive biases; discrepancies are signals, not proof of researcher bias or true absence. Export reproducible data and methods with uncertainty and provenance.
- Protect private locations, sensitive taxa, participant consent and media licenses; enforce appropriate role permissions and API limits. No reverse engineering obscured locations.

## Pilot and delivery
1. Verify iNaturalist API permissions, terms, project types and review workflows.
2. Build campaign configuration and linked-project discovery with a small researcher pilot.
3. Add effort-aware scoring, optional identification assistance and review queues.
4. Add expected-versus-observed analysis and assess incentive-induced bias before scaling.

Pilot inspiration: Never Home Alone (https://www.inaturalist.org/projects/never-home-alone-the-wild-life-of-homes), linked to The Curious Lantern's Science Begins at Home investigation in AetherOS. Treat SpriteDex as the participation layer, not a replacement scientific database.
