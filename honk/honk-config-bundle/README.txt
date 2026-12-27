Honk modular configuration bundle
=================================

Target layout
-------------
/etc/honk/
  config.dae
  config.d/
    00-nodes.dae
    10-groups.dae
    20-dns.dae
    30-routing.dae
    40-global.dae
    50-assets.dae
    60-experimental.dae

Before use
----------
1. Back up your current /etc/honk/config.dae and configuration directory.
2. Replace the placeholder subscription URL in config.d/00-nodes.dae locally.
   Do not share your real subscription URL.
3. IMPORTANT: The exact regional node-name regexes from your original config
   were not recoverable in the context available while packaging. The regional
   filters in 10-groups.dae are conservative generic matches. Compare them
   against your original regexes and adjust them to your actual node names.
4. This package uses the DNS policy-group alignment discussed in the chat.
   Honk 0.1.0 beta 8-R1 must parse and accept the named DNS upstreams and
   response upstream expression as written. Validate before relying on it.
5. DNS AAAA queries are rejected, as in your supplied DNS configuration.
6. The routing fallback remains Final. The DNS default remote uses Proxy.
   Therefore, the default DNS and default connection policy are not guaranteed
   to use the same selected node when Final differs from Proxy.

Install (run on OpenWrt)
------------------------
cp -a /etc/honk /etc/honk.backup.$(date +%Y%m%d-%H%M%S)
unzip honk-config-bundle.zip -d /tmp/honk-config-bundle
cp /tmp/honk-config-bundle/config.dae /etc/honk/config.dae
mkdir -p /etc/honk/config.d
cp /tmp/honk-config-bundle/config.d/*.dae /etc/honk/config.d/
chmod 600 /etc/honk/config.dae /etc/honk/config.d/*.dae
/etc/init.d/honk restart
logread -e honk

If Honk fails to start, restore the backup and inspect the first parser error.
This package does not contain credentials or the user's real subscription URL.
