This checklist applies to all repositories in the OpenConext Github org.

# General

1. Visibility is always public. Private repos live elsewhere.
1. Access is only given to org-wide generic teams. People that need write access to a repositories are invited to such a team. Ideally people are members of exactly one team.
1. Default branch is named `main`
1. Set LICENSE to Apache-2.0
1. Disable merge commits
1. Contributors file alles wordt apache2
1. Headers in file: part of openconext, see readme and license.

# PHP-specific

1. Symfony projects have the following settings:
    1. `fragments` and `esi` to `false` in framework.yaml
    1. no hardcoded APP secret committed

1. Git flow versus github flow.
    1. Github flow


# Java-specific


# End of life

If a component is obsoleted, the repository will:
1. Be marked as "archived" in the repository settings
1. And be transferred to the OpenConext-Attic Github org.

# Discussion items: maybe add when agreed and then update al repos to conform

These things are not currently the case but might be good to add if there's agreement.

1. Decide on security monitoring toolset Java and implement identically
1. Protect main branch
1. Protect tags
