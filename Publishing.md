Before attempting to publish, you must have a P(ersonal) A(ccess) T(oken) that has publising priviledges ([see](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token)). As well, you _may_ need to `npm login --registry=https://npm.pkg.github.com` using that token.

To publish, make sure you're on master and have pulled the latest and fetched all tags.

Publish package and expo demo
`yarn p --patch`

Push version bump and new tag
`git push --follow-tags`
