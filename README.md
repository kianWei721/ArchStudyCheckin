# ArchStudyCheckin

## Local credentials

Set `DB_USERNAME` and `DB_PASSWORD` in the process environment before starting the backend. `DB_URL` optionally overrides the local JDBC URL. Set `JWT_SECRET` to an independently generated signing secret of at least 32 bytes; never reuse a public example. Build with Maven rather than running old committed target output. Do not commit actual credentials or local configuration. Previously committed credentials must be rotated if they were ever used outside disposable development environments.
