# wg-easy Docker Compose Configuration

An example Docker Compose file for wg-easy.

## Additional Setup

If running on Fedora Server (or some other distributions), you may need to run the following on the host machine to allow wg-easy to startup properly:

```bash
echo -e "iptable_nat\nip6table_nat" | sudo tee /etc/modules-load.d/wg-easy.conf
sudo systemctl restart systemd-modules-load.service
```

See [Github Issue #290](https://github.com/wg-easy/wg-easy/issues/290#issuecomment-1159465924) for more information.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
