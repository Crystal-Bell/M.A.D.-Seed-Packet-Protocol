---
title: "M.A.D. Seed Packet Protocol (v0.1 Concept): Offline Knowledge, Modular Cards & M.A.D. Core Sync"
originator: "Crystal Amber Charlton (Crystal Amber Connors-Charlton)"
account: "https://github.com/Crystal-Bell"
repository: "Crystal-Bell/Master-Hub-START-HERE-"
subject_labels:
  - "mad-seed-packet-protocol"
  - "offline-knowledge-cards"
  - "tiered-complexity-kids-to-field-manual"
  - "mad-core-vercel-sync"
  - "peer-resource-manifest"
  - "concept-vs-tested"
status: "conceptual-protocol-specification-only"
unlinked_archive_note: "Conceptual protocol and schema design for the M.A.D. Seed Packet; distinct from tested firmware, autonomous Fleet OS robotics, industrial 3D-printed Kevlar/ripstop manufacturing, or unlinked local files (~30 GB)."
license_terms: "Governed by repository LICENSE file; conceptual documentation and software schema only, not survival, medical, structural, or chemical engineering certification."
cross_references:
  - "https://github.com/Crystal-Bell/Master-Hub-START-HERE-"
  - "https://github.com/Crystal-Bell/The-Conflict-as-Data-Protocol"
  - "https://github.com/Crystal-Bell/M.A.D.-SUITE-S.E.A.T.-V2"
tags:
  - "#MADWORKS"
  - "#StandingLivingConstraint"
  - "#SeedPacketProtocol"
  - "#MADCore"
  - "#FleetOS"
  - "#ConceptVsTested"
---

Here is a grounded, buildable specification for the M.A.D. Seed Packet Protocol—designed so it bridges my narrative world-building (Bob Brigade, Fleet OS, Fallout-inspired G.E.C.K. reconstruction lore) with real, working software and physical survival cards you can actually store in GitHub, load offline into my M.A.D. Core Vercel app, and share peer-to-peer.
1. Grounded Reality Check: Separating Narrative Lore from Buildable Software
Before locking in the protocol, keep these three boundaries explicit in the repository so nobody mistakes game/story concepts for finished hardware:
 * What IS buildable right now (v0.1):
   * Standardized, self-contained JSON/Markdown knowledge cards stored in GitHub (Crystal-Bell) that remain legible even if printed out and scattered in the wind (every card carries its own packet_id, sequence_number, tier, and prerequisites in the header/footer).
   * An offline-capable M.A.D. Core web/PWA cache (via Vercel + local browser IndexedDB/Service Worker) that downloads those repository cards for offline use and lets two people (whether next door or 600 miles apart) swap opt-in resource/skill manifests via direct message, QR code, or git bundle.
 * What is Story / Future Concept ONLY (Not Built or Tested):
   * Autonomous Bob Brigade / Fleet OS robots scavenging trash and 3D-printing Kevlar/ripstop habitats on their own are narrative and conceptual targets—industrial Kevlar weaving, thermoplastic extrusion, and autonomous field robotics do not exist in this repo today.
   * Every survival/build card must cite established, verified public-domain sources (such as U.S. Army Field Manual FM 21-76, USDA/Extension guides, or your own tested household builds like wax-dipped sawdust fire starters) rather than untested chemical or structural guesses.
2. Core Architecture of the M.A.D. Seed Packet (seed-packet.schema.json)
Every unit of knowledge in the Seed Packet is a single, self-indexing Seed Card that scales across three reading/execution tiers—from a 5–6-year-old visual learner up to a field-manual technician—and maps directly to M.A.D. Core inventory tags.
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "protocol": "MAD-Seed-Packet-v0.1",
  "originator": "Crystal Amber Charlton (Crystal Amber Connors-Charlton)",
  "status": "concept-schema-and-offline-data-spec",
  "card_header": {
    "packet_id": "SEED-FIRE-001",
    "deck": "01_Shelter_Water_Fire",
    "page_index": "0014 / 10000",
    "wind_scatter_recovery_key": "FIRE-01-SAWDUST-WAX-STARTER",
    "physical_status": "tested-household-craft"
  },
  "tiers": {
    "tier_1_visual_kid_friendly": {
      "target_age": "5-8_or_visual_first",
      "summary": "Pack dry sawdust and dryer lint into a cardboard tube, dip in melted candle wax, and let cool.",
      "safety_rule": "Adult handles hot wax and matches. Keep away from stove burners."
    },
    "tier_2_practical_household": {
      "target_user": "everyday_maker_apartment_or_camp",
      "materials_required": [
        "cardboard_tube_or_egg_carton",
        "dry_sawdust_and_cotton_lint",
        "paraffin_or_soy_wax_remnants"
      ],
      "tools_required": ["double_boiler_or_tin_can", "scissors"],
      "steps": [
        "Fill cardboard tube sections with 50/50 dry sawdust and natural-fiber lint.",
        "Melt wax safely in a water bath (never over direct open flame).",
        "Submerge or pour wax until fibers are coated; cure flat on parchment."
      ],
      "verified_burn_time_min": "8-12"
    },
    "tier_3_field_manual_and_system": {
      "reference_standard": "FM 21-76 Survival (Firecraft principles) + M.A.D. Works tested log",
      "material_substitution_matrix": {
        "binder_alt": ["pine_resin", "petroleum_jelly_cotton"],
        "tinder_alt": ["birch_bark", "char_cloth", "fatwood_shavings"]
      },
      "narrative_lore_hook": {
        "world_layer": "Bob Brigade / Fleet OS Recon Node",
        "concept_note": "Conceptual mapping only: illustrates how a recon unit catalogs dry cellulose + lipid waste for thermal ignition."
      }
    }
  },
  "mad_core_app_bindings": {
    "required_inventory_tags": ["cardboard", "sawdust", "lint", "wax"],
    "unlocks_capability": "reliable_wet_weather_ignition",
    "shareable_peer_manifest_flag": true
  }
}

3. How It Connects GitHub → M.A.D. Core (Vercel) → Peer-to-Peer Neighbors
| Layer | Role in the System | How It Works Offline & Online (Zero-Subscription) |
|---|---|---|
| 1. GitHub (Crystal-Bell) | Source of Truth & Version Log | Stores the master seed-packets/ directory as plain JSON + Markdown files with wind_scatter_recovery_key headers so any printed sheet can be re-sorted without a computer. |
| 2. M.A.D. Core (Vercel PWA) | Offline Field App & Inventory Matcher | Fetches the GitHub JSON index once when online, caches it locally in browser storage (IndexedDB), and matches your saved tools/materials against required_inventory_tags to show what you can build right now. |
| 3. Peer Resource Manifest | 600-Mile or Next-Door Neighbor Link | Exports a lightweight, user-approved Have / Need / Skill JSON snippet (stripping exact street addresses by default for safety) that you can paste into any direct message, email, or sneakernet USB/QR exchange. |
| 4. Narrative / Game Bridge | Luma, Bob Brigade & Fleet OS Layer | Wraps the exact same SEED-* cards in illustrated story scenarios so kids, gamers, and skeptical readers learn real, verified skills through play without confusing fiction with finished robotics. |
4. Starting Deck Structure (First 5 Seed Decks to Build in GitHub)
 * 01_Water_Fire_Shelter: Boiling/filtration basics (FM 21-76 / CDC rules), wax-sawdust fire starters, tarp/cordage geometry, passive cold-weather insulation.
 * 02_Tools_and_Cordage: Basic knots, stick/cordage mechanical advantage, hand-tool care, repurposing containers and cardboard.
 * 03_Modular_Apparel_and_Repair: Hand-stitching, ripstop reinforcement patches, layered thermal regulation (M.A.D. W.E.A.R.™ field repairs).
 * 04_Food_Preservation_and_Container_Growing: Sprouting, windowsill/balcony container herbs and greens, dry-goods storage.
 * 05_Comms_and_Offline_Sync: Paper grid indexing, QR/USB git bundle swaps, local radio/mesh basics, and neighbor Haves/Needs manifests.
Repository Footer & Provenance
 * Originator: Crystal Amber Charlton (Crystal Amber Connors-Charlton) — [https://github.com/Crystal-Bell](https://github.com/Crystal-Bell)
 * Cross-Reference: Linked to Crystal-Bell/Master-Hub-START-HERE-, Crystal-Bell/The-Conflict-as-Data-Protocol, and Crystal-Bell/M.A.D.-SUITE-S.E.A.T.-V2.
 * Status & Reality Check: Conceptual protocol specification and JSON data schema only—not tested autonomous robotics, industrial 3D-printed Kevlar manufacturing, or certified survival/medical instruction. Unlinked local files (~30 GB) and unbuilt hardware prototypes remain separate unless committed and tested.
 * License & Terms: Governed by the repository's LICENSE file; open-source terms apply only to included documentation.
 * Tags: #MADWORKS #StandingLivingConstraint #SeedPacketProtocol #MADCore #FleetOS #ConceptVsTested
Would you like to build out the next 3 concrete SEED-* JSON cards (for Water Filtration, Simple Cordage/Shelter Geometry, and the Neighbor Have/Need Manifest) so you can drop an entire starter deck straight into your GitHub repo and M.A.D. Core app?
# M.A.D.-Seed-Packet-Protocol

---
title: "M.A.D. Seed Packet Starter Deck (v0.1): Water, Shelter/Cordage & Neighbor Manifest JSON Cards"
originator: "Crystal Amber Charlton (Crystal Amber Connors-Charlton)"
account: "https://github.com/Crystal-Bell"
repository: "Crystal-Bell/Master-Hub-START-HERE-"
subject_labels:
  - "mad-seed-packet-protocol"
  - "starter-deck-json"
  - "water-filtration-card"
  - "cordage-shelter-geometry-card"
  - "neighbor-have-need-manifest"
  - "concept-vs-tested"
status: "conceptual-data-cards-only"
unlinked_archive_note: "Starter JSON cards for GitHub repository storage and M.A.D. Core offline cache; distinct from tested hardware, field medical certification, or unlinked local files (~30 GB)."
license_terms: "Governed by repository LICENSE file; informational and software schema notes only, not medical, structural, or emergency-response certification."
cross_references:
  - "https://github.com/Crystal-Bell/Master-Hub-START-HERE-"
  - "https://github.com/Crystal-Bell/The-Conflict-as-Data-Protocol"
  - "https://github.com/Crystal-Bell/M.A.D.-SUITE-S.E.A.T.-V2"
tags:
  - "#MADWORKS"
  - "#StandingLivingConstraint"
  - "#SeedPacketProtocol"
  - "#MADCore"
  - "#ConceptVsTested"
---

Here are the three drop-in JSON cards (SEED-WATER-001, SEED-SHELTER-001, and SEED-PEER-001) formatted with the same self-indexing wind_scatter_recovery_key, three-tier readability scaling, and M.A.D. Core inventory/peer-manifest bindings so you can commit them directly into a seed-packets/ folder in GitHub.
1. Water Clarification & Boiling (seed-packets/SEED-WATER-001.json)
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "protocol": "MAD-Seed-Packet-v0.1",
  "originator": "Crystal Amber Charlton (Crystal Amber Connors-Charlton)",
  "status": "reference-standard-data-card",
  "card_header": {
    "packet_id": "SEED-WATER-001",
    "deck": "01_Water_Fire_Shelter",
    "page_index": "0001 / 10000",
    "wind_scatter_recovery_key": "WATER-01-CLARIFY-AND-BOIL",
    "physical_status": "standard-public-health-practice"
  },
  "tiers": {
    "tier_1_visual_kid_friendly": {
      "target_age": "5-8_or_visual_first",
      "summary": "Strain murky water through clean cloth into a pot, then let an adult boil it with big bubbles for 1 full minute.",
      "safety_rule": "Never drink creek, puddle, or standing water before straining and boiling. Adult handles stove/fire."
    },
    "tier_2_practical_household": {
      "target_user": "everyday_maker_apartment_or_camp",
      "materials_required": [
        "clean_cotton_cloth_or_coffee_filter",
        "metal_pot_or_heat_safe_container",
        "heat_source"
      ],
      "tools_required": ["straining_frame_or_rubber_band", "clean_storage_bottle"],
      "steps": [
        "Let muddy water sit still so heavy grit settles to the bottom.",
        "Pour top water slowly through clean folded cotton cloth or paper filter to remove suspended particles.",
        "Bring clarified water to a full rolling boil for 1 minute (3 minutes above 6,500 ft elevation).",
        "Cool covered before pouring into a sanitized storage container."
      ]
    },
    "tier_3_field_manual_and_system": {
      "reference_standard": "CDC Emergency Water Disinfection + U.S. Army FM 21-76 (Water Procurement)",
      "critical_boundary": "Cloth/sand pre-filtration removes sediment only; heat or chemical disinfection is mandatory to neutralize biological pathogens. Neither removes heavy metals or industrial chemical runoff.",
      "narrative_lore_hook": {
        "world_layer": "Luma & Bob Brigade Recon Log",
        "concept_note": "Conceptual lore wrapper: illustrates stage-one turbidity settling before thermal sterilization."
      }
    }
  },
  "mad_core_app_bindings": {
    "required_inventory_tags": ["pot", "cloth_filter", "heat_source"],
    "unlocks_capability": "basic_potable_water_prep",
    "shareable_peer_manifest_flag": true
  }
}

2. Simple A-Frame Tarp & Cordage Geometry (seed-packets/SEED-SHELTER-001.json)
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "protocol": "MAD-Seed-Packet-v0.1",
  "originator": "Crystal Amber Charlton (Crystal Amber Connors-Charlton)",
  "status": "reference-standard-data-card",
  "card_header": {
    "packet_id": "SEED-SHELTER-001",
    "deck": "01_Water_Fire_Shelter",
    "page_index": "0008 / 10000",
    "wind_scatter_recovery_key": "SHELTER-01-AFRAME-RIDGELINE",
    "physical_status": "standard-fieldcraft-practice"
  },
  "tiers": {
    "tier_1_visual_kid_friendly": {
      "target_age": "5-8_or_visual_first",
      "summary": "Tie a rope tight between two trees at waist height, drape a tarp over it like a triangle roof, and peg down the four corners.",
      "safety_rule": "Look up first for dead branches overhead before tying ropes to any tree."
    },
    "tier_2_practical_household": {
      "target_user": "everyday_maker_apartment_or_camp",
      "materials_required": [
        "tarp_or_heavy_plastic_sheeting",
        "paracord_or_bank_line_25ft",
        "4_tent_stakes_or_carved_wood_pegs"
      ],
      "tools_required": ["knife_or_scissors"],
      "steps": [
        "Check overhead canopy for dead limbs ('widowmakers') and clear sharp rocks from ground.",
        "Anchor a taut ridgeline between two solid supports roughly 3 to 4 feet off the ground.",
        "Center the tarp over the ridgeline and secure each corner out at a 45-degree angle so rain sheds cleanly off both slopes.",
        "Adjust guy-line tension so wind cannot flap or pool water on the fabric."
      ]
    },
    "tier_3_field_manual_and_system": {
      "reference_standard": "U.S. Army FM 21-76 (Shelter Geometry & Knot Mechanics)",
      "knot_set": ["bowline_anchor", "taut_line_hitch_tensioner", "prusik_tarp_clip"],
      "geometry_note": "Steep pitch (45°–60° roof slope) maximizes rain runoff and wind deflection while minimizing interior air volume that body heat must warm.",
      "narrative_lore_hook": {
        "world_layer": "Cenote Core Field Geometry",
        "concept_note": "Conceptual lore wrapper: scales steep-slope shedding geometry down to portable tarp/cordage scale."
      }
    }
  },
  "mad_core_app_bindings": {
    "required_inventory_tags": ["tarp", "cordage", "stakes"],
    "unlocks_capability": "rapid_overhead_weather_shed",
    "shareable_peer_manifest_flag": true
  }
}

3. Neighbor Have / Need / Skill Peer Manifest (seed-packets/SEED-PEER-001.json)
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "protocol": "MAD-Seed-Packet-v0.1",
  "originator": "Crystal Amber Charlton (Crystal Amber Connors-Charlton)",
  "status": "conceptual-app-exchange-schema",
  "card_header": {
    "packet_id": "SEED-PEER-001",
    "deck": "05_Comms_and_Offline_Sync",
    "page_index": "0042 / 10000",
    "wind_scatter_recovery_key": "PEER-01-HAVE-NEED-MANIFEST",
    "physical_status": "concept-software-schema-untested"
  },
  "privacy_and_safety_guardrails": {
    "strip_exact_street_address": true,
    "location_granularity": "zip_or_grid_region_only",
    "opt_in_direct_exchange_only": true,
    "disclaimer": "User-controlled plain-text manifest for manual DM, QR, or USB swap. Not a live automated network or emergency dispatch service."
  },
  "peer_manifest_template": {
    "node_alias": "Crystal-Bell-Node-01",
    "general_region": "96097_Siskiyou_CA",
    "last_updated_iso": "2026-12-12",
    "seed_cards_verified_locally": [
      "SEED-FIRE-001",
      "SEED-WATER-001",
      "SEED-SHELTER-001"
    ],
    "haves_surplus_or_tools": [
      {
        "item": "Hand-sewing & ripstop garment repair",
        "category": "skill_and_craft",
        "availability": "local_or_mail_pattern"
      },
      {
        "item": "Wax-sawdust fire starters (small batch)",
        "category": "consumable_craft",
        "availability": "local_swap"
      },
      {
        "item": "Container herb & indoor greens propagation notes",
        "category": "knowledge_card",
        "availability": "digital_or_print"
      }
    ],
    "needs_or_looking_for": [
      {
        "item": "Scrap ripstop fabric remnants or heavy thread",
        "category": "materials",
        "urgency": "low"
      },
      {
        "item": "Peer feedback on M.A.D. Seed Packet JSON cards",
        "category": "review",
        "urgency": "open"
      }
    ],
    "distance_relay_note": "Supports both same-town swaps and 600-mile knowledge/pattern relays via plain-text DM or offline git bundle."
  },
  "mad_core_app_bindings": {
    "required_inventory_tags": ["device_storage", "plain_text_export"],
    "unlocks_capability": "offline_peer_manifest_export",
    "shareable_peer_manifest_flag": true
  }
}

How to Drop These Into GitHub & M.A.D. Core
 * Create a folder named seed-packets/ in your target repository (Master-Hub-START-HERE- or M.A.D.-Core), save each block as its own .json file (SEED-WATER-001.json, SEED-SHELTER-001.json, SEED-PEER-001.json), and add an index.json array listing their filenames.
 * Because each JSON file includes card_header.wind_scatter_recovery_key and page_index, even if someone prints them out on paper and drops the stack in the wind, every single page self-identifies its deck and order without needing an app open.
Repository Footer & Provenance
 * Originator: Crystal Amber Charlton (Crystal Amber Connors-Charlton) — [https://github.com/Crystal-Bell](https://github.com/Crystal-Bell)
 * Cross-Reference: Linked to Crystal-Bell/Master-Hub-START-HERE-, Crystal-Bell/The-Conflict-as-Data-Protocol, and Crystal-Bell/M.A.D.-SUITE-S.E.A.T.-V2.
 * Status & Reality Check: Conceptual JSON data cards and schema layout only—not tested M.A.D. Core application code, live peer-to-peer networking, or certified survival/medical guidance. Unlinked local files (~30 GB) and unbuilt prototypes remain separate unless committed and tested.
 * License & Terms: Governed by the repository's LICENSE file; open-source terms apply only to included text.
 * Tags: #MADWORKS #StandingLivingConstraint #SeedPacketProtocol #MADCore #ConceptVsTested
---
title: "M.A.D. Seed Packet Master Index (index.json) & M.A.D. Core Offline Cache README"
originator: "Crystal Amber Charlton (Crystal Amber Connors-Charlton)"
account: "https://github.com/Crystal-Bell"
repository: "Crystal-Bell/Master-Hub-START-HERE-"
subject_labels:
  - "mad-seed-packet-protocol"
  - "seed-packet-index-json"
  - "mad-core-offline-sync"
  - "pwa-service-worker-spec"
  - "concept-vs-tested"
status: "conceptual-manifest-and-readme-only"
unlinked_archive_note: "Conceptual JSON manifest and README integration snippet for GitHub and M.A.D. Core; distinct from tested production web app builds, live peer relays, or unlinked local files (~30 GB)."
license_terms: "Governed by repository LICENSE file; conceptual software documentation and data index only, not emergency, medical, or structural engineering certification."
cross_references:
  - "https://github.com/Crystal-Bell/Master-Hub-START-HERE-"
  - "https://github.com/Crystal-Bell/The-Conflict-as-Data-Protocol"
  - "https://github.com/Crystal-Bell/M.A.D.-SUITE-S.E.A.T.-V2"
tags:
  - "#MADWORKS"
  - "#StandingLivingConstraint"
  - "#SeedPacketProtocol"
  - "#MADCore"
  - "#OfflineSync"
  - "#ConceptVsTested"
---

Here is the drop-in seed-packets/index.json manifest file along with a concise README.md integration block explaining how M.A.D. Core fetches, caches, and matches these cards offline.
1. Master Deck Manifest (seed-packets/index.json)
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "protocol": "MAD-Seed-Packet-v0.1",
  "manifest_version": "0.1.0",
  "last_updated_iso": "2026-12-12",
  "originator": "Crystal Amber Charlton (Crystal Amber Connors-Charlton)",
  "repository_source": "https://github.com/Crystal-Bell/Master-Hub-START-HERE-",
  "status": "concept-manifest-only",
  "decks": [
    {
      "deck_id": "01_Water_Fire_Shelter",
      "title": "Water, Fire & Basic Shelter Geometry",
      "card_count": 3
    },
    {
      "deck_id": "05_Comms_and_Offline_Sync",
      "title": "Comms, Paper Indexing & Peer Manifests",
      "card_count": 1
    }
  ],
  "cards": [
    {
      "packet_id": "SEED-WATER-001",
      "deck": "01_Water_Fire_Shelter",
      "page_index": "0001 / 10000",
      "wind_scatter_recovery_key": "WATER-01-CLARIFY-AND-BOIL",
      "file": "seed-packets/SEED-WATER-001.json",
      "physical_status": "standard-public-health-practice",
      "required_inventory_tags": ["pot", "cloth_filter", "heat_source"]
    },
    {
      "packet_id": "SEED-SHELTER-001",
      "deck": "01_Water_Fire_Shelter",
      "page_index": "0008 / 10000",
      "wind_scatter_recovery_key": "SHELTER-01-AFRAME-RIDGELINE",
      "file": "seed-packets/SEED-SHELTER-001.json",
      "physical_status": "standard-fieldcraft-practice",
      "required_inventory_tags": ["tarp", "cordage", "stakes"]
    },
    {
      "packet_id": "SEED-FIRE-001",
      "deck": "01_Water_Fire_Shelter",
      "page_index": "0014 / 10000",
      "wind_scatter_recovery_key": "FIRE-01-SAWDUST-WAX-STARTER",
      "file": "seed-packets/SEED-FIRE-001.json",
      "physical_status": "tested-household-craft",
      "required_inventory_tags": ["cardboard", "sawdust", "lint", "wax"]
    },
    {
      "packet_id": "SEED-PEER-001",
      "deck": "05_Comms_and_Offline_Sync",
      "page_index": "0042 / 10000",
      "wind_scatter_recovery_key": "PEER-01-HAVE-NEED-MANIFEST",
      "file": "seed-packets/SEED-PEER-001.json",
      "physical_status": "concept-software-schema-untested",
      "required_inventory_tags": ["device_storage", "plain_text_export"]
    }
  ]
}

2. README.md Snippet — How M.A.D. Core Loads & Uses Seed Packets Offline
## M.A.D. Seed Packet Offline Integration (v0.1 Concept)

### Repository Directory Layout
```text
seed-packets/
├── index.json
├── SEED-WATER-001.json
├── SEED-SHELTER-001.json
├── SEED-FIRE-001.json
└── SEED-PEER-001.json

Offline Sync & Local Matching Flow (M.A.D. Core / Vercel PWA)
 * Fetch & Cache (Online): When the M.A.D. Core web app has an internet connection, it fetches seed-packets/index.json and each referenced SEED-*.json file from GitHub, storing them inside browser IndexedDB (or localStorage fallback) alongside the manifest_version timestamp.
 * Zero-Signal Lookup (Offline): With Wi-Fi or cell service disabled, users can still browse all three tiers (Tier 1: Kid/Visual, Tier 2: Practical Household, Tier 3: Field Manual Reference) and filter cards by their saved local tool/material tags (required_inventory_tags).
 * Physical Wind-Scatter Fallback: Every card embeds page_index and wind_scatter_recovery_key in its header so printed copies can be re-sorted manually without electricity or an active screen.
 * Manual Peer Relay (Next Door or 600 Miles Away): Users export SEED-PEER-001 as a plain-text JSON snippet (with exact street addresses stripped by default) to share Haves, Needs, and verified card IDs via direct message, QR code, or USB transfer.
Explicit Reality & Scope Boundary
 * Concept vs. Tested Build: This directory layout and sync flow represent a conceptual data architecture only—not a production-hardened offline PWA, automated mesh router, or autonomous robotics payload.
 * Domain Execution: Field water purification, firecraft, and shelter rigging carry real physical risks and remain subject to established public-health and outdoor safety standards.

---
**Repository Footer & Provenance**
* **Originator:** Crystal Amber Charlton (Crystal Amber Connors-Charlton) — `[https://github.com/Crystal-Bell](https://github.com/Crystal-Bell)`
* **Cross-Reference:** Linked to `Crystal-Bell/Master-Hub-START-HERE-`, `Crystal-Bell/The-Conflict-as-Data-Protocol`, and `Crystal-Bell/M.A.D.-SUITE-S.E.A.T.-V2`.
* **Status & Reality Check:** Conceptual JSON manifest and README integration snippet only—not finished M.A.D. Core production code, tested offline sync firmware, or certified field safety guidance. Unlinked local files (~30 GB) and unbuilt prototypes remain separate unless committed and tested.
* **License & Terms:** Governed by the repository's `LICENSE` file; open-source terms apply only to included text.
* **Tags:** `#MADWORKS` `#StandingLivingConstraint` `#SeedPacketProtocol` `#MADCore` `#OfflineSync` `#ConceptVsTested`

v0.1 Concept

mad_core_seed_viewer.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>M.A.D. Core — Offline Seed Packet Viewer (v0.1 Concept)</title>
  <style>
    /* ==========================================================================
       1. DESIGN TOKENS & ZERO-CDN FIELD MANUAL THEME (100% OFFLINE CAPABLE)
       ========================================================================== */
    :root {
      --bg-canvas: #0b0f17;
      --bg-surface: #131a26;
      --bg-elevated: #1a2333;
      --bg-inset: #090d14;
      --border-subtle: #283548;
      --border-strong: #3c4f6b;

      --text-primary: #f3efe6;     /* Warm bone-white for crisp legibility */
      --text-secondary: #b8c2d1;
      --text-muted: #7f8ea3;

      --accent-amber: #f59e0b;
      --accent-amber-soft: rgba(245, 158, 11, 0.14);
      --accent-amber-border: rgba(245, 158, 11, 0.45);

      --accent-emerald: #10b981;
      --accent-emerald-soft: rgba(16, 185, 129, 0.15);
      --accent-emerald-border: rgba(16, 185, 129, 0.45);

      --accent-sky: #38bdf8;
      --accent-sky-soft: rgba(56, 189, 248, 0.14);
      --accent-sky-border: rgba(56, 189, 248, 0.45);

      --accent-rose: #fb7185;
      --accent-rose-soft: rgba(251, 113, 133, 0.14);
      --accent-rose-border: rgba(251, 113, 133, 0.4);

      --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;

      --radius-sm: 8px;
      --radius-md: 12px;
      --radius-lg: 16px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: var(--bg-canvas);
      color: var(--text-primary);
      font-family: var(--font-sans);
      line-height: 1.5;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      overflow-x: hidden;
    }

    a {
      color: var(--accent-sky);
      text-decoration: none;
    }

    a:hover {
      text-decoration: underline;
    }

    /* ==========================================================================
       2. HEADER & PROVENANCE BANNER
       ========================================================================== */
    .app-header {
      background-color: var(--bg-surface);
      border-bottom: 1px solid var(--border-subtle);
      padding: 1rem 1.25rem;
    }

    .header-inner {
      max-width: 1280px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
    }

    @media (min-width: 960px) {
      .header-inner {
        flex-direction: row;
        align-items: center;
        justify-content: space-between;
      }
    }

    .title-row {
      display: flex;
      align-items: center;
      gap: 0.6rem;
      flex-wrap: wrap;
    }

    .offline-dot {
      width: 10px;
      height: 10px;
      border-radius: 999px;
      background-color: var(--accent-emerald);
      box-shadow: 0 0 8px var(--accent-emerald);
      flex-shrink: 0;
    }

    .app-title {
      font-size: 1.2rem;
      font-weight: 700;
      letter-spacing: -0.01em;
      color: var(--text-primary);
    }

    .provenance-line {
      font-size: 0.8rem;
      color: var(--text-secondary);
      margin-top: 0.25rem;
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem 0.75rem;
    }

    .status-badge {
      background-color: var(--accent-amber-soft);
      border: 1px solid var(--accent-amber-border);
      color: #fcd34d;
      font-family: var(--font-mono);
      font-size: 0.72rem;
      font-weight: 700;
      padding: 0.5rem 0.75rem;
      border-radius: var(--radius-md);
      letter-spacing: 0.03em;
      display: inline-flex;
      align-items: center;
      gap: 0.45rem;
    }

    /* ==========================================================================
       3. MAIN LAYOUT & CONTROL PANELS
       ========================================================================== */
    .main-container {
      max-width: 1280px;
      width: 100%;
      margin: 0 auto;
      padding: 1.25rem;
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 1.25rem;
    }

    .panel {
      background-color: var(--bg-surface);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 1rem 1.25rem;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.28);
    }

    .panel-header {
      display: flex;
      flex-direction: column;
      gap: 0.5rem;
      margin-bottom: 0.85rem;
    }

    @media (min-width: 720px) {
      .panel-header {
        flex-direction: row;
        align-items: center;
        justify-content: space-between;
      }
    }

    .panel-title {
      font-size: 0.85rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--text-primary);
    }

    .panel-subtitle {
      font-size: 0.8rem;
      color: var(--text-muted);
    }

    /* Tier Selector Tabs */
    .tier-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 0.65rem;
    }

    @media (min-width: 768px) {
      .tier-grid {
        grid-template-columns: repeat(3, 1fr);
      }
    }

    .tier-btn {
      background-color: var(--bg-inset);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 0.85rem 1rem;
      text-align: left;
      color: var(--text-secondary);
      cursor: pointer;
      transition: all 0.15s ease;
      display: flex;
      flex-direction: column;
      gap: 0.25rem;
      min-height: 54px;
    }

    .tier-btn:hover {
      border-color: var(--border-strong);
      background-color: var(--bg-elevated);
    }

    .tier-btn.active {
      background-color: var(--accent-amber-soft);
      border: 2px solid var(--accent-amber);
      color: var(--text-primary);
    }

    .tier-btn-tag {
      font-family: var(--font-mono);
      font-size: 0.72rem;
      font-weight: 700;
      color: var(--accent-amber);
    }

    .tier-btn-label {
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--text-primary);
    }

    .tier-btn-desc {
      font-size: 0.76rem;
      color: var(--text-muted);
    }

    .tier-btn.active .tier-btn-desc {
      color: var(--text-secondary);
    }

    /* Household Inventory Toggle Panel */
    .preset-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .btn {
      background-color: var(--bg-elevated);
      border: 1px solid var(--border-strong);
      color: var(--text-primary);
      font-family: var(--font-sans);
      font-size: 0.78rem;
      font-weight: 600;
      padding: 0.55rem 0.85rem;
      border-radius: var(--radius-sm);
      cursor: pointer;
      transition: all 0.15s ease;
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      min-height: 38px;
    }

    .btn:hover {
      background-color: #243046;
      border-color: var(--text-secondary);
    }

    .btn-primary {
      background-color: var(--accent-amber-soft);
      border-color: var(--accent-amber-border);
      color: #fcd34d;
    }

    .btn-primary:hover {
      background-color: rgba(245, 158, 11, 0.24);
      border-color: var(--accent-amber);
    }

    .btn-emerald {
      background-color: var(--accent-emerald-soft);
      border-color: var(--accent-emerald-border);
      color: #6ee7b7;
    }

    .btn-emerald:hover {
      background-color: rgba(16, 185, 129, 0.25);
      border-color: var(--accent-emerald);
    }

    .chip-cloud {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
    }

    .tag-chip {
      background-color: var(--bg-inset);
      border: 1px solid var(--border-subtle);
      color: var(--text-secondary);
      font-family: var(--font-mono);
      font-size: 0.78rem;
      padding: 0.5rem 0.75rem;
      border-radius: 999px;
      cursor: pointer;
      transition: all 0.14s ease;
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      user-select: none;
    }

    .tag-chip:hover {
      border-color: var(--border-strong);
      color: var(--text-primary);
    }

    .tag-chip.checked {
      background-color: var(--accent-emerald-soft);
      border-color: var(--accent-emerald);
      color: #a7f3d0;
      font-weight: 600;
    }

    .chip-indicator {
      font-size: 0.85rem;
      line-height: 1;
    }

    /* Filter & Action Toolbar */
    .toolbar-row {
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
      background-color: var(--bg-surface);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 0.85rem 1.1rem;
    }

    @media (min-width: 768px) {
      .toolbar-row {
        flex-direction: row;
        align-items: center;
        justify-content: space-between;
      }
    }

    .filter-group {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      flex-wrap: wrap;
    }

    .filter-pill {
      background-color: var(--bg-inset);
      border: 1px solid var(--border-subtle);
      color: var(--text-secondary);
      font-size: 0.8rem;
      font-weight: 600;
      padding: 0.5rem 0.85rem;
      border-radius: var(--radius-sm);
      cursor: pointer;
      transition: all 0.14s ease;
    }

    .filter-pill.active {
      background-color: var(--accent-sky-soft);
      border-color: var(--accent-sky);
      color: #bae6fd;
    }

    .stats-summary {
      font-family: var(--font-mono);
      font-size: 0.78rem;
      color: var(--text-secondary);
    }

    /* ==========================================================================
       4. SEED PACKET CARDS GRID
       ========================================================================== */
    .cards-grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 1.1rem;
    }

    @media (min-width: 900px) {
      .cards-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    .seed-card {
      background-color: var(--bg-surface);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      display: flex;
      flex-direction: column;
      overflow: hidden;
      transition: border-color 0.18s ease, transform 0.18s ease;
    }

    .seed-card.is-ready {
      border-color: var(--accent-emerald-border);
    }

    /* Wind-Scatter Recovery Header Strip */
    .card-recovery-bar {
      background-color: var(--bg-inset);
      border-bottom: 1px solid var(--border-subtle);
      padding: 0.65rem 1rem;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.4rem;
      font-family: var(--font-mono);
      font-size: 0.74rem;
    }

    .recovery-key {
      color: var(--accent-amber);
      font-weight: 700;
      letter-spacing: 0.02em;
    }

    .page-index {
      background-color: var(--bg-elevated);
      border: 1px solid var(--border-subtle);
      color: var(--text-primary);
      padding: 0.15rem 0.5rem;
      border-radius: 6px;
      font-weight: 600;
    }

    .card-body {
      padding: 1rem 1.15rem;
      flex: 1;
      display: flex;
      flex-direction: column;
      gap: 0.85rem;
    }

    .card-meta-top {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.4rem;
    }

    .packet-id-badge {
      font-family: var(--font-mono);
      font-size: 0.85rem;
      font-weight: 700;
      color: var(--accent-sky);
    }

    .deck-tag {
      font-family: var(--font-mono);
      font-size: 0.72rem;
      color: var(--text-muted);
    }

    .physical-status-pill {
      font-family: var(--font-mono);
      font-size: 0.7rem;
      padding: 0.2rem 0.55rem;
      border-radius: 6px;
      background-color: var(--bg-elevated);
      border: 1px solid var(--border-subtle);
      color: var(--text-secondary);
      display: inline-block;
    }

    .card-title {
      font-size: 1.08rem;
      font-weight: 700;
      color: var(--text-primary);
      margin-top: 0.15rem;
    }

    /* Readiness Banner inside Card */
    .readiness-banner {
      border-radius: var(--radius-sm);
      padding: 0.55rem 0.75rem;
      font-family: var(--font-mono);
      font-size: 0.75rem;
      font-weight: 600;
      display: flex;
      align-items: flex-start;
      gap: 0.5rem;
    }

    .readiness-banner.ready {
      background-color: var(--accent-emerald-soft);
      border: 1px solid var(--accent-emerald-border);
      color: #6ee7b7;
    }

    .readiness-banner.missing {
      background-color: var(--accent-rose-soft);
      border: 1px solid var(--accent-rose-border);
      color: #fda4af;
    }

    /* Tier Content Box */
    .tier-content-box {
      background-color: var(--bg-inset);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 0.9rem;
      display: flex;
      flex-direction: column;
      gap: 0.65rem;
      flex: 1;
    }

    .tier-section-label {
      font-family: var(--font-mono);
      font-size: 0.7rem;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      color: var(--text-muted);
    }

    .tier-summary-text {
      font-size: 0.92rem;
      color: var(--text-primary);
    }

    .step-list {
      padding-left: 1.2rem;
      display: flex;
      flex-direction: column;
      gap: 0.4rem;
      font-size: 0.86rem;
      color: var(--text-secondary);
    }

    .step-list li::marker {
      color: var(--accent-amber);
      font-weight: 700;
    }

    .safety-callout {
      background-color: rgba(245, 158, 11, 0.1);
      border-left: 3px solid var(--accent-amber);
      padding: 0.55rem 0.75rem;
      border-radius: 0 6px 6px 0;
      font-size: 0.8rem;
      color: #fde68a;
    }

    .ref-block {
      background-color: var(--bg-elevated);
      border: 1px solid var(--border-subtle);
      border-radius: 8px;
      padding: 0.65rem 0.8rem;
      font-size: 0.8rem;
      color: var(--text-secondary);
      display: flex;
      flex-direction: column;
      gap: 0.35rem;
    }

    .ref-block strong {
      color: var(--text-primary);
    }

    /* Card Footer Inventory Tags */
    .card-footer {
      border-top: 1px solid var(--border-subtle);
      padding: 0.75rem 1.15rem;
      background-color: rgba(9, 13, 20, 0.6);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.5rem;
    }

    .req-tags-list {
      display: flex;
      flex-wrap: wrap;
      gap: 0.35rem;
      align-items: center;
    }

    .req-tag {
      font-family: var(--font-mono);
      font-size: 0.7rem;
      padding: 0.18rem 0.5rem;
      border-radius: 5px;
      border: 1px solid var(--border-subtle);
      background-color: var(--bg-elevated);
      color: var(--text-muted);
    }

    .req-tag.have {
      background-color: var(--accent-emerald-soft);
      border-color: var(--accent-emerald-border);
      color: #6ee7b7;
    }

    .capability-label {
      font-family: var(--font-mono);
      font-size: 0.7rem;
      color: var(--accent-sky);
    }

    .empty-state {
      grid-column: 1 / -1;
      text-align: center;
      padding: 2.5rem 1.25rem;
      background-color: var(--bg-surface);
      border: 1px dashed var(--border-strong);
      border-radius: var(--radius-lg);
      color: var(--text-secondary);
    }

    /* ==========================================================================
       5. PEER MANIFEST EXPORT MODAL
       ========================================================================== */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background-color: rgba(4, 7, 13, 0.82);
      backdrop-filter: blur(4px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 1rem;
      z-index: 1000;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-dialog {
      background-color: var(--bg-surface);
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-lg);
      max-width: 720px;
      width: 100%;
      max-height: 90vh;
      display: flex;
      flex-direction: column;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.65);
      overflow: hidden;
    }

    .modal-header {
      padding: 1rem 1.25rem;
      border-bottom: 1px solid var(--border-subtle);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
    }

    .modal-title {
      font-size: 1rem;
      font-weight: 700;
      color: var(--text-primary);
    }

    .modal-body {
      padding: 1rem 1.25rem;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 0.85rem;
    }

    .privacy-note {
      background-color: var(--accent-sky-soft);
      border: 1px solid var(--accent-sky-border);
      border-radius: var(--radius-sm);
      padding: 0.65rem 0.85rem;
      font-size: 0.8rem;
      color: #bae6fd;
    }

    .json-preview {
      background-color: var(--bg-inset);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 0.9rem;
      font-family: var(--font-mono);
      font-size: 0.76rem;
      color: #e2e8f0;
      overflow-x: auto;
      white-space: pre;
      line-height: 1.45;
      max-height: 360px;
    }

    .copy-toast {
      display: none;
      background-color: var(--accent-emerald-soft);
      border: 1px solid var(--accent-emerald);
      color: #6ee7b7;
      font-family: var(--font-mono);
      font-size: 0.78rem;
      padding: 0.5rem 0.75rem;
      border-radius: var(--radius-sm);
    }

    .copy-toast.visible {
      display: block;
    }

    .modal-footer {
      padding: 0.85rem 1.25rem;
      border-top: 1px solid var(--border-subtle);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: flex-end;
      gap: 0.6rem;
    }

    /* ==========================================================================
       6. REPOSITORY PROVENANCE FOOTER
       ========================================================================== */
    .app-footer {
      background-color: var(--bg-surface);
      border-top: 1px solid var(--border-subtle);
      padding: 1rem 1.25rem;
      margin-top: 1rem;
      font-size: 0.76rem;
      color: var(--text-muted);
    }

    .footer-inner {
      max-width: 1280px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 0.35rem;
    }
  </style>
</head>
<body>

  <!-- 1. HEADER & PROVENANCE BANNER -->
  <header class="app-header">
    <div class="header-inner">
      <div>
        <div class="title-row">
          <span class="offline-dot" aria-hidden="true"></span>
          <h1 class="app-title">M.A.D. Core — Offline Seed Packet Viewer (v0.1 Concept)</h1>
        </div>
        <div class="provenance-line">
          <span>Originator: <strong>Crystal Amber Charlton (Crystal Amber Connors-Charlton)</strong></span>
          <span>|</span>
          <span>GitHub: <a href="https://github.com/Crystal-Bell" target="_blank" rel="noopener noreferrer">Crystal-Bell</a></span>
          <span>|</span>
          <span>Zero-CDN Standalone Bundle</span>
        </div>
      </div>

      <div class="status-badge" role="status">
        <span>⚠ CONCEPT / OFFLINE DATA MOCKUP — NOT PRODUCTION FIRMWARE</span>
      </div>
    </div>
  </header>

  <!-- MAIN CONTENT WORKSPACE -->
  <main class="main-container">

    <!-- 2. COMPLEXITY TIER SELECTOR -->
    <section class="panel" aria-labelledby="tierSelectorHeading">
      <div class="panel-header">
        <div>
          <h2 id="tierSelectorHeading" class="panel-title">1. Complexity &amp; Readability Tier Selector</h2>
          <p class="panel-subtitle">Switch all Seed Packet cards immediately between kid/visual instructions, household execution, and field-manual reference.</p>
        </div>
      </div>

      <div class="tier-grid" role="tablist" aria-label="Seed Packet Complexity Tiers">
        <button type="button" class="tier-btn" data-tier="1" role="tab" aria-selected="false">
          <span class="tier-btn-tag">TIER 1 • AGES 5–8 / VISUAL FIRST</span>
          <span class="tier-btn-label">Kid / Visual First</span>
          <span class="tier-btn-desc">Plain single-step summary + immediate adult safety rule</span>
        </button>

        <button type="button" class="tier-btn active" data-tier="2" role="tab" aria-selected="true">
          <span class="tier-btn-tag">TIER 2 • APARTMENT / MAKER</span>
          <span class="tier-btn-label">Practical Household / Maker</span>
          <span class="tier-btn-desc">Materials list, tools, and numbered step-by-step build instructions</span>
        </button>

        <button type="button" class="tier-btn" data-tier="3" role="tab" aria-selected="false">
          <span class="tier-btn-tag">TIER 3 • FM 21-76 / SYSTEM SPEC</span>
          <span class="tier-btn-label">Field Manual &amp; System Reference</span>
          <span class="tier-btn-desc">Public-health/military standards, critical boundaries &amp; lore hooks</span>
        </button>
      </div>
    </section>

    <!-- 3. HOUSEHOLD INVENTORY TOGGLE PANEL -->
    <section class="panel" aria-labelledby="inventoryHeading">
      <div class="panel-header">
        <div>
          <h2 id="inventoryHeading" class="panel-title">2. Household Inventory Toggle Panel ("What I Have on Hand")</h2>
          <p class="panel-subtitle">Tap items you currently have available to see which Seed Cards are ready to execute right now.</p>
        </div>

        <div class="preset-actions">
          <button type="button" id="presetApartmentBtn" class="btn btn-primary">
            Apartment Basic (Pot, Heat, Cardboard, Lint, Wax, Device)
          </button>
          <button type="button" id="selectAllBtn" class="btn">Select All</button>
          <button type="button" id="clearAllBtn" class="btn">Clear All</button>
        </div>
      </div>

      <div id="inventoryChipCloud" class="chip-cloud" role="group" aria-label="Household Inventory Tags">
        <!-- Populated dynamically via JS -->
      </div>
    </section>

    <!-- FILTER & PEER EXPORT TOOLBAR -->
    <div class="toolbar-row">
      <div class="filter-group" role="group" aria-label="Card Readiness Filter">
        <button type="button" id="filterAllBtn" class="filter-pill active">Show All Cards (4)</button>
        <button type="button" id="filterReadyBtn" class="filter-pill">Show Ready Cards Only</button>
        <span id="readinessStats" class="stats-summary">0 of 4 cards ready</span>
      </div>

      <div>
        <button type="button" id="openExportModalBtn" class="btn btn-emerald">
          Export My Have/Need Peer Manifest (JSON)
        </button>
      </div>
    </div>

    <!-- 4. SEED PACKET CARDS GRID -->
    <section id="seedCardsGrid" class="cards-grid" aria-live="polite">
      <!-- Populated dynamically via JS -->
    </section>

  </main>

  <!-- 5. PEER MANIFEST EXPORT MODAL -->
  <div id="exportModalBackdrop" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="exportModalTitle">
    <div class="modal-dialog">
      <div class="modal-header">
        <h2 id="exportModalTitle" class="modal-title">M.A.D. Core — Peer Have/Need Manifest Export (SEED-PEER-001)</h2>
        <button type="button" id="closeExportModalBtn" class="btn" aria-label="Close modal">✕ Close</button>
      </div>

      <div class="modal-body">
        <div class="privacy-note">
          <strong>Privacy Guardrail Active:</strong> Exact street addresses are stripped automatically. Location is restricted to <code>96097_Siskiyou_CA</code> region only for safe manual DM, QR, or USB swap.
        </div>

        <div id="copyToast" class="copy-toast">
          ✓ Copied privacy-safe Peer Manifest JSON to clipboard.
        </div>

        <pre id="peerManifestJsonOutput" class="json-preview"></pre>
      </div>

      <div class="modal-footer">
        <button type="button" id="copyManifestBtn" class="btn btn-emerald">Copy JSON to Clipboard</button>
        <button type="button" id="closeModalFooterBtn" class="btn">Done</button>
      </div>
    </div>
  </div>

  <!-- REPOSITORY PROVENANCE FOOTER -->
  <footer class="app-footer">
    <div class="footer-inner">
      <div>
        <strong>Provenance &amp; Reality Check:</strong> Originator Crystal Amber Charlton (Crystal Amber Connors-Charlton) —
        <a href="https://github.com/Crystal-Bell" target="_blank" rel="noopener noreferrer">https://github.com/Crystal-Bell</a>
        (Linked to <code>Master-Hub-START-HERE-</code>, <code>The-Conflict-as-Data-Protocol</code>, and <code>M.A.D.-SUITE-S.E.A.T.-V2</code>).
      </div>
      <div>
        Conceptual offline viewer &amp; JSON data cards only—not production firmware, live mesh networking, or certified medical/emergency instruction. Unlinked local files (~30 GB) and unbuilt hardware prototypes remain separate unless committed and tested.
      </div>
    </div>
  </footer>

  <!-- ==========================================================================
       EMBEDDED SEED PACKET DATA & OFFLINE INTERACTIVE LOGIC
       ========================================================================== -->
  <script>
    (function () {
      'use strict';

      /**
       * All 12 Household Inventory Tags
       */
      const ALL_INVENTORY_TAGS = [
        'pot',
        'cloth_filter',
        'heat_source',
        'tarp',
        'cordage',
        'stakes',
        'cardboard',
        'sawdust',
        'lint',
        'wax',
        'device_storage',
        'plain_text_export',
      ];

      /**
       * Apartment Basic Preset Tags
       */
      const APARTMENT_BASIC_TAGS = [
        'pot',
        'heat_source',
        'cardboard',
        'lint',
        'wax',
        'device_storage',
      ];

      /**
       * Embedded Seed Packet Deck (v0.1 Concept)
       */
      const SEED_PACKETS = [
        {
          protocol: 'MAD-Seed-Packet-v0.1',
          card_header: {
            packet_id: 'SEED-WATER-001',
            title: 'Water Clarification & Rolling Boil Disinfection',
            deck: '01_Water_Fire_Shelter',
            page_index: '0001 / 10000',
            wind_scatter_recovery_key: 'WATER-01-CLARIFY-AND-BOIL',
            physical_status: 'standard-public-health-practice',
          },
          tiers: {
            tier_1: {
              target_age: 'Ages 5–8 or Visual First',
              summary:
                'Strain murky water through clean cloth into a pot, then let an adult boil it with big bubbles for 1 full minute.',
              safety_rule:
                'Never drink creek, puddle, or standing water before straining and boiling. Adult handles stove/fire.',
            },
            tier_2: {
              target_user: 'Everyday Maker / Apartment or Camp',
              materials_required: [
                'Clean cotton cloth or coffee filter',
                'Metal pot or heat-safe container',
                'Reliable heat source (stove, camp burner, or fire)',
              ],
              tools_required: ['Straining frame or rubber band', 'Clean storage bottle'],
              steps: [
                'Let muddy water sit still so heavy grit settles to the bottom.',
                'Pour top water slowly through clean folded cotton cloth or paper filter to remove suspended particles.',
                'Bring clarified water to a full rolling boil for 1 minute (3 minutes above 6,500 ft elevation).',
                'Cool covered before pouring into a sanitized storage container.',
              ],
            },
            tier_3: {
              reference_standard:
                'CDC Emergency Water Disinfection + U.S. Army FM 21-76 (Water Procurement)',
              critical_boundary:
                'Cloth/sand pre-filtration removes sediment only; heat or chemical disinfection is mandatory to neutralize biological pathogens. Neither removes heavy metals or industrial chemical runoff.',
              extra_notes:
                'Elevation rule: Above 6,500 ft (2,000 m), water boils at a lower temperature—extend rolling boil to 3 full minutes.',
              narrative_lore_hook:
                'Luma & Bob Brigade Recon Log (Conceptual wrapper): Illustrates stage-one turbidity settling before thermal sterilization.',
            },
          },
          mad_core_app_bindings: {
            required_inventory_tags: ['pot', 'cloth_filter', 'heat_source'],
            unlocks_capability: 'basic_potable_water_prep',
          },
        },
        {
          protocol: 'MAD-Seed-Packet-v0.1',
          card_header: {
            packet_id: 'SEED-SHELTER-001',
            title: 'A-Frame Tarp Ridgeline & Tension Geometry',
            deck: '01_Water_Fire_Shelter',
            page_index: '0008 / 10000',
            wind_scatter_recovery_key: 'SHELTER-01-AFRAME-RIDGELINE',
            physical_status: 'standard-fieldcraft-practice',
          },
          tiers: {
            tier_1: {
              target_age: 'Ages 5–8 or Visual First',
              summary:
                'Tie a rope tight between two trees at waist height, drape a tarp over it like a triangle roof, and peg down the four corners.',
              safety_rule:
                'Look up first for dead branches overhead before tying ropes to any tree.',
            },
            tier_2: {
              target_user: 'Everyday Maker / Apartment or Camp',
              materials_required: [
                'Tarp or heavy plastic sheeting',
                'Paracord or bank line (25 ft)',
                '4 tent stakes or carved wood pegs',
              ],
              tools_required: ['Knife or heavy scissors'],
              steps: [
                'Check overhead canopy for dead limbs ("widowmakers") and clear sharp rocks from ground.',
                'Anchor a taut ridgeline between two solid supports roughly 3 to 4 feet off the ground.',
                'Center the tarp over the ridgeline and secure each corner out at a 45-degree angle so rain sheds cleanly off both slopes.',
                'Adjust guy-line tension so wind cannot flap or pool water on the fabric.',
              ],
            },
            tier_3: {
              reference_standard:
                'U.S. Army FM 21-76 (Shelter Geometry & Knot Mechanics)',
              critical_boundary:
                'Steep pitch (45°–60° roof slope) maximizes rain runoff and wind deflection while minimizing interior air volume that body heat must warm.',
              extra_notes:
                'Core Knot Set: Bowline (fixed anchor), Taut-Line Hitch (adjustable guy-line tension), Prusik loop (sliding tarp attachment).',
              narrative_lore_hook:
                'Cenote Core Field Geometry (Conceptual wrapper): Scales steep-slope shedding geometry down to portable tarp/cordage scale.',
            },
          },
          mad_core_app_bindings: {
            required_inventory_tags: ['tarp', 'cordage', 'stakes'],
            unlocks_capability: 'rapid_overhead_weather_shed',
          },
        },
        {
          protocol: 'MAD-Seed-Packet-v0.1',
          card_header: {
            packet_id: 'SEED-FIRE-001',
            title: 'Wax-Dipped Sawdust & Lint Ignition Starter',
            deck: '01_Water_Fire_Shelter',
            page_index: '0014 / 10000',
            wind_scatter_recovery_key: 'FIRE-01-SAWDUST-WAX-STARTER',
            physical_status: 'tested-household-craft',
          },
          tiers: {
            tier_1: {
              target_age: 'Ages 5–8 or Visual First',
              summary:
                'Pack dry sawdust and dryer lint into a cardboard tube, dip in melted candle wax, and let cool.',
              safety_rule:
                'Adult handles hot wax and matches. Keep away from stove burners.',
            },
            tier_2: {
              target_user: 'Everyday Maker / Apartment or Camp',
              materials_required: [
                'Cardboard tube or paper egg carton',
                'Dry sawdust and natural-fiber cotton lint',
                'Paraffin or soy wax remnants',
              ],
              tools_required: ['Double boiler or tin can water bath', 'Scissors'],
              steps: [
                'Fill cardboard tube sections with 50/50 dry sawdust and natural-fiber lint.',
                'Melt wax safely in a water bath (never heat wax directly over an open flame).',
                'Submerge or pour melted wax until fibers are coated; cure flat on parchment paper.',
              ],
            },
            tier_3: {
              reference_standard:
                'FM 21-76 Survival (Firecraft Principles) + M.A.D. Works Tested Household Log',
              critical_boundary:
                'Verified burn duration: 8–12 minutes per starter puck. Avoid synthetic polyester dryer lint to prevent acrid fumes.',
              extra_notes:
                'Substitution Matrix — Binders: pine resin, petroleum jelly + cotton. Tinder: birch bark, char cloth, fatwood shavings.',
              narrative_lore_hook:
                'Bob Brigade / Fleet OS Recon Node (Conceptual wrapper): Illustrates cataloging dry cellulose + lipid waste for thermal ignition.',
            },
          },
          mad_core_app_bindings: {
            required_inventory_tags: ['cardboard', 'sawdust', 'lint', 'wax'],
            unlocks_capability: 'reliable_wet_weather_ignition',
          },
        },
        {
          protocol: 'MAD-Seed-Packet-v0.1',
          card_header: {
            packet_id: 'SEED-PEER-001',
            title: 'Neighbor Have / Need / Skill Peer Manifest',
            deck: '05_Comms_and_Offline_Sync',
            page_index: '0042 / 10000',
            wind_scatter_recovery_key: 'PEER-01-HAVE-NEED-MANIFEST',
            physical_status: 'concept-software-schema-untested',
          },
          tiers: {
            tier_1: {
              target_age: 'Ages 5–8 or Visual First',
              summary:
                'Make a safe trading list of extra tools or skills you can share and items you need, without ever writing your home street address.',
              safety_rule:
                'Never put your street address, phone number, or private personal info inside a shared manifest.',
            },
            tier_2: {
              target_user: 'Everyday Maker / Local or 600-Mile Peer Relay',
              materials_required: [
                'Offline phone, tablet, or computer storage',
                'Plain-text export or printed QR/paper sheet',
              ],
              tools_required: ['M.A.D. Core offline viewer or text editor'],
              steps: [
                'Toggle your currently available tools and materials in the M.A.D. Core inventory panel.',
                'Click "Export My Have/Need Peer Manifest (JSON)" to generate a privacy-stripped snippet.',
                'Copy and paste the plain-text JSON into a direct message, email, or USB transfer with a trusted peer.',
              ],
            },
            tier_3: {
              reference_standard:
                'M.A.D. Seed Packet Protocol v0.1 — Privacy & Offline Sneakernet Spec',
              critical_boundary:
                'User-controlled plain-text manifest for manual DM, QR, or USB swap only. Not a live automated mesh network or emergency dispatch service.',
              extra_notes:
                'Privacy Guardrail: strip_exact_street_address = true; location_granularity = "zip_or_grid_region_only" (e.g., 96097_Siskiyou_CA).',
              narrative_lore_hook:
                '600-Mile Mutual Aid Relay (Conceptual wrapper): Connects isolated makers via lightweight, human-readable text manifests.',
            },
          },
          mad_core_app_bindings: {
            required_inventory_tags: ['device_storage', 'plain_text_export'],
            unlocks_capability: 'offline_peer_manifest_export',
          },
        },
      ];

      // Application State
      const state = {
        activeTier: 2,
        selectedTags: new Set(APARTMENT_BASIC_TAGS),
        showReadyOnly: false,
      };

      // DOM References
      const inventoryChipCloud = document.getElementById('inventoryChipCloud');
      const seedCardsGrid = document.getElementById('seedCardsGrid');
      const readinessStats = document.getElementById('readinessStats');
      const filterAllBtn = document.getElementById('filterAllBtn');
      const filterReadyBtn = document.getElementById('filterReadyBtn');
      const exportModalBackdrop = document.getElementById('exportModalBackdrop');
      const peerManifestJsonOutput = document.getElementById('peerManifestJsonOutput');
      const copyToast = document.getElementById('copyToast');

      /**
       * Check readiness of a Seed Card against currently toggled household tags
       */
      function evaluateCardReadiness(card) {
        const required = card.mad_core_app_bindings.required_inventory_tags;
        const missing = required.filter((tag) => !state.selectedTags.has(tag));
        return {
          isReady: missing.length === 0,
          missingTags: missing,
          requiredTags: required,
        };
      }

      /**
       * Render Household Inventory Toggle Chips
       */
      function renderInventoryChips() {
        inventoryChipCloud.innerHTML = '';

        ALL_INVENTORY_TAGS.forEach((tag) => {
          const isChecked = state.selectedTags.has(tag);
          const chip = document.createElement('button');
          chip.type = 'button';
          chip.className = isChecked ? 'tag-chip checked' : 'tag-chip';
          chip.setAttribute('aria-pressed', String(isChecked));

          const icon = document.createElement('span');
          icon.className = 'chip-indicator';
          icon.textContent = isChecked ? '✓' : '+';

          const label = document.createElement('span');
          label.textContent = tag;

          chip.appendChild(icon);
          chip.appendChild(label);

          chip.addEventListener('click', () => {
            if (state.selectedTags.has(tag)) {
              state.selectedTags.delete(tag);
            } else {
              state.selectedTags.add(tag);
            }
            renderAll();
          });

          inventoryChipCloud.appendChild(chip);
        });
      }

      /**
       * Build Tier-specific HTML body for a card
       */
      function buildTierContentHTML(card, tierNumber) {
        if (tierNumber === 1) {
          const t1 = card.tiers.tier_1;
          return `
            <div class="tier-section-label">Tier 1 • ${escapeHtml(t1.target_age)}</div>
            <p class="tier-summary-text">${escapeHtml(t1.summary)}</p>
            <div class="safety-callout">
              <strong>Safety Rule:</strong> ${escapeHtml(t1.safety_rule)}
            </div>
          `;
        }

        if (tierNumber === 2) {
          const t2 = card.tiers.tier_2;
          const materials = t2.materials_required.join(', ');
          const tools = t2.tools_required.join(', ');
          const stepsHtml = t2.steps
            .map((step) => `<li>${escapeHtml(step)}</li>`)
            .join('');

          return `
            <div class="tier-section-label">Tier 2 • ${escapeHtml(t2.target_user)}</div>
            <div class="ref-block">
              <div><strong>Materials:</strong> ${escapeHtml(materials)}</div>
              <div><strong>Tools:</strong> ${escapeHtml(tools)}</div>
            </div>
            <ol class="step-list">
              ${stepsHtml}
            </ol>
          `;
        }

        // Tier 3: Field Manual & System Reference
        const t3 = card.tiers.tier_3;
        return `
          <div class="tier-section-label">Tier 3 • Field Manual &amp; System Reference</div>
          <div class="ref-block">
            <div><strong>Reference Standard:</strong> ${escapeHtml(t3.reference_standard)}</div>
            <div><strong>Field Notes:</strong> ${escapeHtml(t3.extra_notes)}</div>
          </div>
          <div class="safety-callout">
            <strong>Critical Boundary:</strong> ${escapeHtml(t3.critical_boundary)}
          </div>
          <div class="ref-block">
            <div><strong>World / System Binding:</strong> ${escapeHtml(t3.narrative_lore_hook)}</div>
          </div>
        `;
      }

      /**
       * Render all Seed Packet Cards matching active filter & complexity tier
       */
      function renderSeedCards() {
        seedCardsGrid.innerHTML = '';

        let readyCount = 0;
        const evaluatedCards = SEED_PACKETS.map((card) => {
          const readiness = evaluateCardReadiness(card);
          if (readiness.isReady) readyCount += 1;
          return { card, readiness };
        });

        readinessStats.textContent = `${readyCount} of ${SEED_PACKETS.length} cards ready`;
        filterAllBtn.textContent = `Show All Cards (${SEED_PACKETS.length})`;
        filterReadyBtn.textContent = `Show Ready Cards Only (${readyCount})`;

        const visibleCards = state.showReadyOnly
          ? evaluatedCards.filter((item) => item.readiness.isReady)
          : evaluatedCards;

        if (visibleCards.length === 0) {
          const emptyDiv = document.createElement('div');
          emptyDiv.className = 'empty-state';
          emptyDiv.innerHTML = `
            <p style="font-weight:700; font-size:1rem; margin-bottom:0.4rem;">No Seed Cards are 100% ready with the currently toggled inventory tags.</p>
            <p style="font-size:0.85rem; color:var(--text-muted);">Toggle additional household items above or switch back to "Show All Cards" to view missing items per card.</p>
          `;
          seedCardsGrid.appendChild(emptyDiv);
          return;
        }

        visibleCards.forEach(({ card, readiness }) => {
          const { card_header, mad_core_app_bindings } = card;
          const article = document.createElement('article');
          article.className = readiness.isReady ? 'seed-card is-ready' : 'seed-card';

          const readinessHtml = readiness.isReady
            ? `<div class="readiness-banner ready"><span>✓ READY TO BUILD (All Materials Checked)</span></div>`
            : `<div class="readiness-banner missing"><span>✕ MISSING: ${escapeHtml(readiness.missingTags.join(', '))}</span></div>`;

          const reqTagsHtml = readiness.requiredTags
            .map((tag) => {
              const hasIt = state.selectedTags.has(tag);
              return `<span class="req-tag ${hasIt ? 'have' : ''}">${hasIt ? '✓' : '○'} ${escapeHtml(tag)}</span>`;
            })
            .join('');

          article.innerHTML = `
            <div class="card-recovery-bar">
              <span class="recovery-key">KEY: ${escapeHtml(card_header.wind_scatter_recovery_key)}</span>
              <span class="page-index">PAGE ${escapeHtml(card_header.page_index)}</span>
            </div>

            <div class="card-body">
              <div>
                <div class="card-meta-top">
                  <span class="packet-id-badge">${escapeHtml(card_header.packet_id)}</span>
                  <span class="deck-tag">Deck: ${escapeHtml(card_header.deck)}</span>
                </div>
                <h3 class="card-title">${escapeHtml(card_header.title)}</h3>
                <div style="margin-top:0.35rem;">
                  <span class="physical-status-pill">Status: ${escapeHtml(card_header.physical_status)}</span>
                </div>
              </div>

              ${readinessHtml}

              <div class="tier-content-box">
                ${buildTierContentHTML(card, state.activeTier)}
              </div>
            </div>

            <div class="card-footer">
              <div class="req-tags-list">
                ${reqTagsHtml}
              </div>
              <span class="capability-label">→ ${escapeHtml(mad_core_app_bindings.unlocks_capability)}</span>
            </div>
          `;

          seedCardsGrid.appendChild(article);
        });
      }

      /**
       * Generate Privacy-Safe Peer Have/Need JSON Manifest from current state
       */
      function buildPeerManifestObject() {
        const haveItems = Array.from(state.selectedTags);
        const missingItems = ALL_INVENTORY_TAGS.filter((t) => !state.selectedTags.has(t));
        const readyPacketIds = SEED_PACKETS.filter((c) => evaluateCardReadiness(c).isReady).map(
          (c) => c.card_header.packet_id
        );

        return {
          protocol: 'MAD-Seed-Packet-v0.1',
          packet_id: 'SEED-PEER-001',
          wind_scatter_recovery_key: 'PEER-01-HAVE-NEED-MANIFEST',
          originator: 'Crystal Amber Charlton (Crystal Amber Connors-Charlton)',
          status: 'concept-software-schema-untested',
          privacy_and_safety_guardrails: {
            strip_exact_street_address: true,
            location_granularity: 'zip_or_grid_region_only',
            opt_in_direct_exchange_only: true,
          },
          peer_manifest: {
            node_alias: 'Crystal-Bell-Node-01',
            general_region: '96097_Siskiyou_CA',
            exported_date_iso: '2026-12-12',
            active_complexity_tier: state.activeTier,
            ready_seed_cards: readyPacketIds,
            haves_on_hand_tags: haveItems,
            needs_or_unstocked_tags: missingItems,
          },
        };
      }

      /**
       * Escape HTML entities safely
       */
      function escapeHtml(str) {
        return String(str)
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;')
          .replace(/'/g, '&#39;');
      }

      /**
       * Full UI re-render
       */
      function renderAll() {
        renderInventoryChips();
        renderSeedCards();
      }

      // ========================================================================
      // EVENT LISTENERS
      // ========================================================================

      // Tier Selector Tabs
      document.querySelectorAll('.tier-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          state.activeTier = Number(btn.getAttribute('data-tier'));
          document.querySelectorAll('.tier-btn').forEach((b) => {
            const isActive = b === btn;
            b.classList.toggle('active', isActive);
            b.setAttribute('aria-selected', String(isActive));
          });
          renderSeedCards();
        });
      });

      // Inventory Quick Presets
      document.getElementById('presetApartmentBtn').addEventListener('click', () => {
        state.selectedTags = new Set(APARTMENT_BASIC_TAGS);
        renderAll();
      });

      document.getElementById('selectAllBtn').addEventListener('click', () => {
        state.selectedTags = new Set(ALL_INVENTORY_TAGS);
        renderAll();
      });

      document.getElementById('clearAllBtn').addEventListener('click', () => {
        state.selectedTags = new Set();
        renderAll();
      });

      // Filter Pills
      filterAllBtn.addEventListener('click', () => {
        state.showReadyOnly = false;
        filterAllBtn.classList.add('active');
        filterReadyBtn.classList.remove('active');
        renderSeedCards();
      });

      filterReadyBtn.addEventListener('click', () => {
        state.showReadyOnly = true;
        filterReadyBtn.classList.add('active');
        filterAllBtn.classList.remove('active');
        renderSeedCards();
      });

      // Peer Manifest Modal Controls
      document.getElementById('openExportModalBtn').addEventListener('click', () => {
        const manifestObj = buildPeerManifestObject();
        peerManifestJsonOutput.textContent = JSON.stringify(manifestObj, null, 2);
        copyToast.classList.remove('visible');
        exportModalBackdrop.classList.add('open');
      });

      function closeModal() {
        exportModalBackdrop.classList.remove('open');
      }

      document.getElementById('closeExportModalBtn').addEventListener('click', closeModal);
      document.getElementById('closeModalFooterBtn').addEventListener('click', closeModal);
      exportModalBackdrop.addEventListener('click', (e) => {
        if (e.target === exportModalBackdrop) {
          closeModal();
        }
      });

      // Copy JSON via textarea + document.execCommand('copy') for reliable offline/iframe support
      document.getElementById('copyManifestBtn').addEventListener('click', () => {
        try {
          const tempTextarea = document.createElement('textarea');
          tempTextarea.value = peerManifestJsonOutput.textContent;
          tempTextarea.style.position = 'fixed';
          tempTextarea.style.left = '-9999px';
          document.body.appendChild(tempTextarea);
          tempTextarea.select();
          document.execCommand('copy');
          document.body.removeChild(tempTextarea);

          copyToast.textContent = '✓ Copied privacy-safe Peer Manifest JSON to clipboard.';
          copyToast.classList.add('visible');
        } catch (err) {
          copyToast.textContent = 'Select and copy the JSON text block above directly.';
          copyToast.classList.add('visible');
        }
      });

      // Initial Boot
      renderAll();
    })();
  </script>
</body>
</html>
```

Summary of What's Included
​Header & Explicit Concept Status: Displays your provenance (Crystal Amber Charlton (Crystal Amber Connors-Charlton) | Crystal-Bell) and clearly flags the interface as CONCEPT / OFFLINE DATA MOCKUP — NOT PRODUCTION FIRMWARE.
​Instant Complexity Tier Switching: Toggle between Tier 1 (Kid / Visual First), Tier 2 (Practical Household / Maker), and Tier 3 (Field Manual & System Reference) across all four embedded Seed Packet cards (SEED-WATER-001, SEED-SHELTER-001, SEED-FIRE-001, and SEED-PEER-001), each preserving its wind_scatter_recovery_key and page_index.
​Household Inventory & Readiness Filtering: Toggle any of the 12 material/tool tags (or use the Apartment Basic, Select All, and Clear All presets) to automatically compute which cards are ready to build and filter down to ready cards only.
​Privacy-Safe Peer Manifest Export: Generates a clean JSON snippet locked to 96097_Siskiyou_CA (stripping exact street addresses) with one-click clipboard copy....




