This checklist applies to all repositories in the OpenConext Github org.

# General

1. Visibility is always public. Private repos live elsewhere.
1. Access is only given to org-wide generic teams. People that need write access to a repositories are invited to such a team. Ideally people are members of exactly one team.

# PHP-specific

1. Symfony projects have the following settings:
    1. `fragments` and `esi` to `false` in framework.yaml
    1. no hardcoded APP secret committed

# Java-specific


# End of life

If a component is obsoleted, the repository will:
1. Be marked as "archived" in the repository settings
1. And be transferred to the OpenConext-Attic Github org.