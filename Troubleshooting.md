# Troubleshooting

## Audio streams get broken

During long meetings, there's a change that the audio stream between two users
get broken. _Ignoring_ and _unignoring_ her/him (using the `ignore` button)
could fix the issue.

Issue #78 contain more information about this problem.

## Instability

As a rule of thumb, if connections are not working as expected (some users can't connect,
choppy audio/video, etc.), maybe it's time to restart the Janus server.

    service restart janus
