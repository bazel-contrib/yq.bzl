# host alias test

This e2e covers `@yq//:yq`, the host alias repo, _in isolation_.

The alias points to the binary in the sibling `@yq_{platform}` repository.
This workspace checks that using the alias alone fetches that repository.
`e2e/smoke` also builds `yq()` targets, which can fetch it through the toolchain.
