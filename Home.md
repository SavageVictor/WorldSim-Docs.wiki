# WorldSim Documentation

A complex world simulation featuring emergent AI behavior, dynamic economies, and rich factional politics.

[Get Started](#-quick-start)
[View on GitHub](https://github.com/SavageVictor/WorldSim-Docs)

---

## 📚 Documentation Structure

### AI Systems

The AI systems define how NPCs think, feel, and interact with each other and the world.

**Core Systems (MVP):**
- [Executive Summary](/SavageVictor/WorldSim-Docs/wiki/AI-Core-01-Executive-Summary) - Philosophy & priorities
- [NPC Tiering](/SavageVictor/WorldSim-Docs/wiki/AI-Core-02-NPC-Tiering-System) - 90/9/1 distribution
- [Personality System](/SavageVictor/WorldSim-Docs/wiki/AI-Core-03-Personality-System) - 7 traits driving behavior
- [Relationships](/SavageVictor/WorldSim-Docs/wiki/AI-Core-04-Relationship-System) - Multi-dimensional bonds
- [Factions](/SavageVictor/WorldSim-Docs/wiki/AI-Core-05-Faction-System) - Group dynamics
- [Occupations](/SavageVictor/WorldSim-Docs/wiki/AI-Core-06-Occupation-System) - Dynamic careers
- [Needs & Goals](/SavageVictor/WorldSim-Docs/wiki/AI-Core-07-Need-&-Goal-System) - Maslow hierarchy
- [More...](/SavageVictor/WorldSim-Docs/wiki/AI-Systems)

**Enhancements (Post-MVP):**
- [Promotion System](/SavageVictor/WorldSim-Docs/wiki/AI-Enh-02-Promotion-System) - Tier advancement
- [Future Systems](/SavageVictor/WorldSim-Docs/wiki/AI-Enh-03-Future-Systems-Integration) - Religion, combat, etc.
- [More...](/SavageVictor/WorldSim-Docs/wiki/AI-Systems)

### Economic Systems

The economic systems create realistic trade, production, and resource flow dynamics.

**Core Systems (MVP):**
- [Core Philosophy](/SavageVictor/WorldSim-Docs/wiki/Econ-Core-01-Core-Philosophy) - Observable, physical, emergent
- [Resource Systems](/SavageVictor/WorldSim-Docs/wiki/Econ-Core-02-Resource-Systems) - Categories & inventory
- [Production](/SavageVictor/WorldSim-Docs/wiki/Econ-Core-03-Production-Systems) - Extraction & crafting
- [Trade & Commerce](/SavageVictor/WorldSim-Docs/wiki/Econ-Core-04-Trade-&-Commerce) - Networks & discovery
- [Markets](/SavageVictor/WorldSim-Docs/wiki/Econ-Core-05-Market-Systems) - Physical locations
- [More...](/SavageVictor/WorldSim-Docs/wiki/Econ)

**Enhancements (Post-MVP):**
- [Tier 1](/SavageVictor/WorldSim-Docs/wiki/Econ-Enh-02-Tier-1-Enhancements) - Dynamic pricing, negotiation
- [Tier 2](/SavageVictor/WorldSim-Docs/wiki/Econ-Enh-03-Tier-2-Enhancements) - Barter, reputation
- [More...](/SavageVictor/WorldSim-Docs/wiki/Econ)

### Visual Design

- [**Visual Design**](/SavageVictor/WorldSim-Docs/wiki/Visual-Design-Rant) - Art style and camera perspective

### Demo II

- [**Demo II**](/SavageVictor/WorldSim-Docs/wiki/Demo) - Design meeting transcripts and the next steps derived from them
- [**Next Steps**](/SavageVictor/WorldSim-Docs/wiki/Demo-Next-Steps) - Decisions, workstreams, open questions and risks

---

## 🎯 Quick Start

### For Developers

1. Start with [AI Systems - Core](/SavageVictor/WorldSim-Docs/wiki/AI-Systems) to understand foundational behavior systems
2. Review [Economic Systems - Core](/SavageVictor/WorldSim-Docs/wiki/Econ) for economic integration
3. See enhancement documents for post-MVP features

### For Designers

1. Read the **Design Rationale** sections ([AI](/SavageVictor/WorldSim-Docs/wiki/AI-Core-13-Design-Rationale) | [Economy](/SavageVictor/WorldSim-Docs/wiki/Econ-Core-01-Core-Philosophy))
2. Review **Emergence Pattern Examples** in appendices
3. Check **Success Metrics** to understand goals

### For Game Masters / Players

1. Explore **Personality Behavior Examples** ([link](/SavageVictor/WorldSim-Docs/wiki/AI-Core-14-Appendices)) to understand NPC types
2. Study **Faction Dynamics** ([link](/SavageVictor/WorldSim-Docs/wiki/AI-Core-05-Faction-System)) to grasp political systems
3. Learn **Occupation Emergence** ([link](/SavageVictor/WorldSim-Docs/wiki/AI-Core-06-Occupation-System)) to see career paths

---

## 🔑 Key Concepts

### Emergence Over Scripting

Stories emerge from system interactions rather than pre-written narratives. No two playthroughs are identical.

### Observable Economy

Every resource has physical presence. Players can trace wheat from field → barn → market → baker.

### Tiered Complexity

- **90% Tier 1 NPCs**: Simplified simulation (the masses)
- **9% Tier 2 NPCs**: Notable figures with individual relationships
- **1% Tier 3 NPCs**: Major players shaping civilization

### Personality Drives All

7 personality traits (Courage, Loyalty, Ambition, Kind/Cruel, Honest/Deceitful, Rational/Emotional, Traditional/Progressive) determine every decision.

---

## 📊 System Overview

```
┌─────────────────────────────────────────────────────────┐
│                    10,000 NPCs                          │
├─────────────────────────────────────────────────────────┤
│  Personality (7 traits) → Behavior                      │
│  Relationships (faction + individual) → Social Dynamics │
│  Needs (Maslow hierarchy) → Goals                       │
│  Occupations (dynamic) → Economy                        │
│  Memory (events) → Learning                             │
│  Reputation (gossip) → Social Pressure                  │
├─────────────────────────────────────────────────────────┤
│  Individual Decisions → Emergent Civilization           │
└─────────────────────────────────────────────────────────┘
```

---

## 🎨 Design Philosophy

### Three Pillars

1. **Observable**: Players can see and understand cause-and-effect chains
2. **Physical**: Resources exist as actual items, NPCs must travel and carry
3. **Emergent**: Economy, politics, and stories arise from individual NPC decisions

### Core Goals

- ✅ Believable NPCs with distinct personalities
- ✅ Emergent narratives players want to share
- ✅ Scalable to 10,000 NPCs at 60 FPS
- ✅ Deep systems where needed, abstraction where appropriate

---

## 📈 Implementation Status

| System                | Status      | Priority        |
|:--------------------- |:-----------:|:--------------- |
| AI Core               | ✅ Ready     | Must Have (MVP) |
| Economic Core         | ✅ Ready     | Must Have (MVP) |
| AI Enhancements       | 📋 Designed | Post-MVP        |
| Economic Enhancements | 📋 Designed | Post-MVP        |

---

## 💡 Example Emergence Patterns

### Micro (Individual)

- Peasant John kills 7 enemies → Becomes War Hero (Tier 2)
- Merchant Sarah accumulates wealth → Rich Merchant → Political influence

### Meso (Factional)

- House Varlen vs House Marcus rivalry → Civil war
- Merchant guild monopolizes trade → Economic power → Political pressure

### Macro (Civilization)

- Too many soldiers recruited → Farms abandoned → Famine → Banditry → Collapse
- Wise king opens granaries → Crisis averted → Golden age

---

## 🛠️ Technical Details

- **Target Population**: 10,000 NPCs
- **Performance Target**: 60 FPS
- **Technology**: DOTS (Data-Oriented Technology Stack) for Tier 1 batch processing
- **Relationship Tracking**: Tier 2/3 only (200k tracked relationships vs 100M potential)

---

*Last Updated: 2025-01-XX*  
*Status: Ready for Implementation*
