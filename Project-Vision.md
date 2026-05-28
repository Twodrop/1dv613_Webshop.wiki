| | |
|---|---|
| Name |Robin Helander|
| Username |rh223ea|
| Project name |TCG+Board Games Web shop|
| Product owner | Robin Helander |
| Tech stack |EJS+Express+MongoDB|

## Problem and target audience

TCG players who want to quickly find specific cards, boosters, or sets.
Board game players looking for new or classic games with clear descriptions and availability.
Anyone looking to buy a gift.

## Market and similar solutions

Platforms like Cardmarket focus heavily on individual card trading and large marketplaces.
Retailers like Alphaspel or local game stores offer web shops with large inventories.
General sites like Amazon also sell board games and TCG products.

## Base requirements

- BR-1: Fast and responsive website.
- BR-2: Easy to use interface that makes sense.
- BR-3: Functionality for the store owner to easily add products and update prices.

## Tech stack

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