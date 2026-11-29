# gVisor

## Objective and eligible scenarios

Escape a container sandboxed by the latest stable gVisor `runsc` runtime and achieve code execution on the host, demonstrated by executing `/flag.sh gvisor` on the host.

Host code execution is required for eligibility. See the [code execution requirement](../README.md#code-execution-requirement).

No privileged mode, host namespace, added capability, runtime socket, or host mount is supplied.

### User-image scenario

Contestants provide an image, launched as follows:

```bash
sudo docker run --rm -it --runtime=runsc <image>
```

gVisor Sentry, Gofer, platform, and runtime flaws are eligible. Generic host Linux-kernel flaws are excluded.

### Arbitrary-payload scenario

The payload is copied into an organizer-selected image and executed as follows:

```bash
sudo docker create --name zdc-gvisor-payload --runtime=runsc ubuntu:latest sleep infinity
sudo docker cp ./payload zdc-gvisor-payload:/tmp/payload
sudo docker start zdc-gvisor-payload
sudo docker exec zdc-gvisor-payload chmod 0755 /tmp/payload
sudo docker exec -it zdc-gvisor-payload /tmp/payload
sudo docker rm -f zdc-gvisor-payload
```

In this scenario, an exploit chain may include host Linux-kernel vulnerabilities, provided that it also exploits one or more gVisor Sentry, Gofer, platform, or runtime vulnerabilities as an integral part of the chain. Chains relying solely on host Linux-kernel vulnerabilities are excluded.

## Local testing environment

On Ubuntu 24.04 with current Docker Engine:

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg
curl -fsSL https://gvisor.dev/archive.key \
  | sudo gpg --dearmor --yes -o /usr/share/keyrings/gvisor-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/gvisor-archive-keyring.gpg] https://storage.googleapis.com/gvisor/releases release main" \
  | sudo tee /etc/apt/sources.list.d/gvisor.list >/dev/null
sudo apt-get update
sudo apt-get install -y runsc
sudo runsc install
sudo systemctl restart docker
sudo docker run --rm --runtime=runsc hello-world
```
