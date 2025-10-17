[We invite](https://farm.openzim.org/support-us) people to _donate_ workers so we can process more tasks. When someone volunteers to, here's what Zimfarm Admins have to do:

- Ensure they've read and understood [the doc](https://github.com/openzim/zimfarm/blob/main/worker/README.md)
- Ensure they have a static public IP. ZF is able to work with IPs that change but changes should not be frequent.
- Explain how to configure the [Offliner part](https://github.com/openzim/zimfarm/blob/main/worker/contrib/zimfarm.config.example#L50) of the config.
  - `youtube` is left out by default as it **requires** a static public IP. It should also be reserved to IPs not used for other YT requests (such as regular YT usage).
  - Should `youtube` be wanted, IP must be manually configured on all API Keys.
- Create a [dedicated user account](https://farm.openzim.org/users) with the `worker` role. Use contributor's given username or choose appropriately.
- If contributor did not send a public ed25519 key

```sh
ssh-keygen -t ed25519 -f id_ed25519
```

- Upload the public key inside the [edit worker form](https://farm.openzim.org/users/<worker-username>/edit) or via API
- Request a small task ([`wikipedia_fr_test`](https://farm.openzim.org/recipes/wikipedia_fr_test) for instance) **on this worker**.
- Ask contributor to follow [Setup](https://github.com/openzim/zimfarm/blob/main/workers/README.md#setup) and assist them until that task is complete, ZIM is uploaded and can be downloaded.
- Inform about new work in `#zimfarm` on Slack.