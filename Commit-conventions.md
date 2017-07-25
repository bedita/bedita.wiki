
Commit messages should follow [Semantic Commit Messages](http://seesparkbox.com/foundry/semantic_commit_messages) guidelines.

Recommended form for commit is

**`#<issue-number> <type>: message`**

Where `type` must be one of:
  * chore
  * docs
  * feat
  * fix
  * refactor
  * style
  * test

## Examples

 * `#1234 fix: resolve mega controller bug`
 * `#5678 feat: add gravitational waves support`
 * `bedita/otherproject#999 docs: add "supersimmetry theory for dummies" section to wiki`

## Exceptions:
 * if commit is not linked to an issue ti should be a minor one, we may use `[minor]` as a prefix, examples:
   1. `[minor] fix: typo correction`
   2. `[minor] style: coding style`
 * if commit will be part of a new **Pull Request** on a dedicated branch `#<issue-number>` may be omitted
 
## CI
* to skip CI jobs, in case of trivial changes, simply add `[ci skip]` at the end of the commit message like:
   * `[minor] docs: fix typo [ci skip]`
 