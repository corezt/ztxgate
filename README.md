# ZTXGate

Zero Trust Network Access Gateway from [CoreZT](https://corezt.com/ztxgate).

## Trial

Request a trial license at **[corezt.com/trial](https://corezt.com/trial)**.
Your license file arrives by email after signup.

Note: A company email address required.

## Install

Requires Ubuntu 24.04 (amd64).

Grab the latest `.deb` from the [Releases page](https://github.com/corezt/ztxgate/releases/latest), then:

```bash
# 1. Stage your license file
sudo cp license.ztx /tmp/ztx-license.ztx

# 2. Install
sudo dpkg -i ztxgate_<version>_amd64.deb
sudo apt-get install -f    # resolve dependencies if prompted

# 3. Run the setup wizard
sudo ztx-setup.sh
```

The wizard configures WireGuard, PKI, firewall rules, and creates your first admin user.

## License

Use of ZTXGate is governed by the [End User License Agreement](EULA.md).

## Bugs & feedback

- **Report a bug**: [open an issue](https://github.com/corezt/ztxgate/issues/new/choose)
- **Support**: support@corezt.com
