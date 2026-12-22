# llm-in-a-box-relay — the single door through the network wall.
# Runs UNPRIVILEGED (uid 65532), no capabilities, no shell beyond python.
# Policy files are mounted read-only; the only writable mount is the deny
# log directory. Never binds outside its container network (see lbx
# wiring: sessions reach it via an --internal network; vm sessions via a
# 127.0.0.1 guestfwd target).
# Base pinned by version and digest so a release rebuilds the same way;
# Dependabot (.github/dependabot.yml) proposes version and digest updates.
FROM python:3.15.3-alpine3.24@sha256:8dd93c7c85ffa0a934cdbc771f47a0ed90866abb0a0a06ecc3a158764db1d9f1
COPY relay.py /relay.py
RUN adduser -D -H -u 65532 relay
USER relay
ENTRYPOINT ["python3", "-u", "/relay.py"]
