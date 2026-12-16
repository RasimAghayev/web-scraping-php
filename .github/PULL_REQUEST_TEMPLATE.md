# Pull Request

## Description

What does this PR do? Why is it needed?

## Related Issue

Closes #

## Change Type

- [ ] `feat` - New feature
- [ ] `fix` - Bug fix
- [ ] `refactor` - Code restructuring (no behavior change)
- [ ] `perf` - Performance improvement
- [ ] `test` - Adding/updating tests
- [ ] `build` - Build system changes
- [ ] `ci` - CI/CD changes
- [ ] `docs` - Documentation only
- [ ] `chore` - Maintenance
- [ ] `revert` - Reverting a previous commit

## Verification

**Command run locally:**
```bash
docker run --rm -v "$PWD":/app -w /app composer:2 sh -c 'composer install && vendor/bin/phpstan analyse && vendor/bin/phpunit'
```

**Exit code:** 

**Test results:**
- Unit tests: 
- Integration tests: 
- Coverage: 

## Tests

- [ ] New tests added for new functionality
- [ ] Existing tests updated for changes
- [ ] All tests pass locally

## Documentation

- [ ] README.md updated
- [ ] docs/DEPLOYMENT.md updated
- [ ] docs/OPERATIONS.md updated
- [ ] CHANGELOG.md updated
- [ ] API docs updated
- [ ] Code comments updated

## Risk Assessment

**Risk Level**: [Low / Medium / High]

**Potential Impact**:

**Rollback Plan**:

## Checklist

- [ ] PR title is a Conventional Commit (e.g., `feat(auth): add JWT refresh`)
- [ ] One logical change per commit
- [ ] No AI attribution in commits, PR title, or description
- [ ] The verify command above passes locally
- [ ] No secrets or sensitive data in changes
- [ ] Branch named `<type>/<issue>-<slug>` cut from `test`
- [ ] Target branch is `test`

## Additional Notes

Any additional information, screenshots, or context for reviewers.
