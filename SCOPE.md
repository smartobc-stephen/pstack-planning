# Scope

This fork ships a planning add-on for pstack-codex. It keeps five skills: `setup-planning-tracker`, `grill-with-docs`, `wayfinder`, `to-spec`, and `to-tickets`. pstack-codex owns execution planning and implementation.

Changes belong here when they improve one of those five skills or the link between product specs, execution plans, and slice tickets. Add another skill only for a demonstrated planning gap that the five skills and pstack-codex cannot cover. General usefulness is not enough reason to install it in both plugins.

Each code repository selects one planning tracker. Use Linear when client policy permits its GitHub integration. Use GitHub Issues when the client requires GitHub or does not grant integration access. Keep the product spec and execution plan as separate linked issues in either tracker. GitHub remains the code and pull request home.

Upstream skills outside this scope remain available in the Git history and through the `upstream` remote. Review them when updating the fork; do not install them by default.
