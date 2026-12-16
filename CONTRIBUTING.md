# Contributing

Thanks for taking a look. Bug reports, results from your own system and pull requests are all welcome. I review pull requests within a few days.

## Where to start

Issues labelled [`good first issue`](https://github.com/prawalpokharel/cloudsimplus-cei/labels/good%20first%20issue) are small and self-contained. Some other things that would help:

- Add a placement test with three replicas per service
- Read replica counts for the Alibaba 2021 trace's stateful callees from another source
- Add a rack-and-power-domain fault model

If you ran this on your own data or cluster, open an issue with what you saw, even if the result was bad. Negative results are reported in the README like any other.

## Setup

```bash
git clone -b cei-placement https://github.com/prawalpokharel/cloudsimplus
(cd cloudsimplus && mvn install -DskipTests)
mvn package
```

## Before you open a pull request

- Run the tests: `mvn package`
- Keep a pull request to one change, and say in its description what you measured if it changes a result.
- If a change moves a number in the README, update the README in the same pull request.

## Questions

Open an issue, or email prawal.pokharel7@gmail.com.
