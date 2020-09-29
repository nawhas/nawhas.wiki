When you create a pull request targeting `develop` with your branch name ending with `-integration`,
an integration environment will automatically be built, and a link will be posted as a comment on your PR.

### User Accounts

On the integration environment, there are a couple of pre-configured user accounts.

| Email | Password | Type |
| ----- | -------- | ---- |
| moderator@nawhas.com | `secret` | Moderator |
| contributor@nawhas.com | `secret` | Contributor |

Feel free to create your own accounts as well.

### Testing Mail

The integration environments are configured to "fake" emails. You will not receive actual emails from the integration environment.

Instead, you can access a service called MailHog, hosted on each integration environment. For example, if you have an 
integration branch deployed to `pr-123.intg.k8s.nawhas.com`, go to `mail.pr-123.intg.k8s.nawhas.com` to access MailHog. Here, you'll be able to any emails that _would have_ been sent by Nawhas.com.