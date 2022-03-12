Our library is published on a private repository https://maven.pkg.github.com/lafourchette/thefork-qa-utils. So we need credentials to access them. For the test builds we get them via jenkins stored credentials. Hence GITHUB_AUTH_LOGIN and GITHUB_AUTH_TOKEN will point to our credentials when we create/update/run the tests.
But on local we need to follow some steps to achieve that. We need to add GITHUB_AUTH_LOGIN and GITHUB_AUTH_TOKEN as the environment variables on our laptops. To do that,
1. Go to .bash_profile on your mac. (azerty use shift+cmd+fn+; on your home directory and  qwerty use shift+cmd+. )
1. Add the following on the file

`export GITHUB_AUTH_LOGIN="your github login username"`
`export GITHUB_AUTH_TOKEN="you personal access token"  `

> To find the personal access token - https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token
> Do not forget to check the read and write repo box. that will provide you the access.

1. Then reload the .bash_profile using    ``source ~/.bash_profile``

1. On intellij Invalidate caches and restart to make the env variables take effect.