# Docker-compose for elasti-agent and fleet

## Usage

Gen certs

      cd ssl
      ansible-playbook playbook_gen_crt.yml
      openssl x509 -in ssl/crt/ca.crt -noout -sha256 -fingerprint |  sed 's/://g'

Deploy containers

      docker compose up -d --force-recreate

Set policy

- https://localhost/app/fleet/agents
- make default fleet-server policy
- make policy for agent
- change output to `https://siem-elasticsearch-master:9200`
- add output cert fingerprint
- add enroll key for agent in `FLEET_ENROLLMENT_TOKEN` variable

## Documentation
https://www.elastic.co/docs/reference/fleet/agent-environment-variables
