| | |
|---|---|
| Name |Robin Helander|
| Username |rh223ea|
| Project name |TCG+Board Games Web shop|
| Product owner | Robin Helander |
| Tech stack |EJS+Express+MongoDB|

## Problem and target audience

*What problem does your app solve? Who is it for? Be specific - "young adults" is too vague, "university students who need to track shared expenses" is useful.*

TCG players who want to quickly find specific cards, boosters, or sets.
Board game players looking for new or classic games with clear descriptions and availability.
Anyone looking to buy a gift.

## Market and similar solutions

*What similar apps already exist? What do they do well, what do they lack? If nothing is exactly the same, how do users solve this problem today?*

Platforms like Cardmarket focus heavily on individual card trading and large marketplaces.
Retailers like Alphaspel or local game stores offer web shops with large inventories.
General sites like Amazon also sell board games and TCG products.
## Base requirements

*What must the system do to solve the problem? Focus on value, not obvious things like "users can log in". Aim for 3-5 requirements. Full requirements with acceptance criteria go in [Requirements](Requirements).*

- BR-1: Fast and responsive website.
- BR-2: Easy to use interface that makes sense.
- BR-3: Functionality for the store owner to easily add products and update prices.

## Tech stack

*What technologies are you planning to use and why? Motivation can be prior experience, wanting to learn something, or industry relevance. Detailed architectural decisions - component breakdown, deployment diagram, data model - go in [Architecture](Architecture).*

| Part | Technology | Why |
|---|---|---|
| Frontend |EJS| |
| Backend |Node+Express| |
| Database |MongoDB| |
| Deployment |TBD| |

## How the documentation connects

Each artefact builds on the previous one:

```
Project Vision            - high-level goals and base requirements
  ├─ Project Plan & Risks - milestones, scope, risks
  ├─ Architecture         - how the system is structured
  └─ Design               - user personas, wireframes, user flows
       └─ Requirements         - one requirement per user flow (BR-X)
            └─ Test Specification   - test cases that verify each requirement (TC1.1)
                 └─ Test Report     - results from running those tests
```

Fill these in roughly in order - you don't need everything upfront, but Vision should exist before you write design, and requirements before test cases. Architecture should be an educated guess derived from design and requirements, but can change through iterations.

**These are living documents.** Return to them every iteration as your understanding of the problem and solution evolves. A requirement you wrote in iteration 1 may need updating in iteration 3 - that is expected, not a mistake.
