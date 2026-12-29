三个脚本，各管一个核。每个脚本只保留那个核认的 naive 字段，把别的核的字段删掉；**没有 `skip-cert-verify`**。字段依据是之前那张表和 Hako 自己的 naive 字段清单。

## 1. mihomo

```js
// mihomo 专用：naive 只留 protocol / ca / sni / udp / udp-over-tcp(-version) …
function main(config) {
  const norm = (p) => {
    if (!p || p.type !== 'naive') return;
    const quic = p.quic === true || p.protocol === 'quic';
    p.protocol = quic ? 'quic' : 'https';
    delete p.quic;
    delete p['congestion-controller'];
    delete p['quic-congestion-control'];
    delete p.fingerprint;
    delete p['skip-cert-verify'];
  };

  if (Array.isArray(config.proxies)) config.proxies.forEach(norm);

  const providers = config['proxy-providers'];
  if (providers && typeof providers === 'object') {
    for (const name of Object.keys(providers)) {
      const prov = providers[name];
      if (!prov || typeof prov !== 'object') continue;
      if (Array.isArray(prov.payload)) prov.payload.forEach(norm);
      if (prov.type === 'http' || prov.type === 'file') {
        const o = (prov.override = prov.override || {});
        const list = Array.isArray(o['override-expr']) ? o['override-expr']
                   : (o['override-expr'] = o['override-expr'] ? [o['override-expr']] : []);
        const EXPR = [
          '(select(.type == "naive") | .quic) = (.quic // (.protocol == "quic"))',
          '(select(.type == "naive" and .quic == true) | .protocol) = "quic"',
          '(select(.type == "naive" and .quic != true) | .protocol) = "https"',
          '. |= (select(.type == "naive") | with_entries(select(.key != "quic" and .key != "fingerprint" and .key != "congestion-controller" and .key != "quic-congestion-control" and .key != "skip-cert-verify")))',
        ];
        for (const e of EXPR) if (!list.includes(e)) list.push(e);
      }
    }
  }
  return config;
}
```

## 2. Clash.app (Hako)

```js
// Hako 专用：naive 只留 quic / congestion-controller / ca / sni / udp / udp-over-tcp(-version) …
function main(config) {
  const norm = (p) => {
    if (!p || p.type !== 'naive') return;
    const quic = p.quic === true || p.protocol === 'quic';
    p.quic = quic;
    if (quic) {
      p['congestion-controller'] = p['congestion-controller'] || p['quic-congestion-control'] || 'cubic';
    }
    delete p.protocol;
    delete p['quic-congestion-control'];
    delete p.fingerprint;
    delete p['skip-cert-verify'];
  };

  if (Array.isArray(config.proxies)) config.proxies.forEach(norm);

  const providers = config['proxy-providers'];
  if (providers && typeof providers === 'object') {
    for (const name of Object.keys(providers)) {
      const prov = providers[name];
      if (!prov || typeof prov !== 'object') continue;
      if (Array.isArray(prov.payload)) prov.payload.forEach(norm);
      if (prov.type === 'http' || prov.type === 'file') {
        const o = (prov.override = prov.override || {});
        const list = Array.isArray(o['override-expr']) ? o['override-expr']
                   : (o['override-expr'] = o['override-expr'] ? [o['override-expr']] : []);
        const EXPR = [
          '(select(.type == "naive") | .quic) = (.quic // (.protocol == "quic"))',
          '(select(.type == "naive" and .quic == true) | .congestion-controller) = (.congestion-controller // .quic-congestion-control // "cubic")',
          '. |= (select(.type == "naive") | with_entries(select(.key != "protocol" and .key != "fingerprint" and .key != "quic-congestion-control" and .key != "skip-cert-verify")))',
        ];
        for (const e of EXPR) if (!list.includes(e)) list.push(e);
      }
    }
  }
  return config;
}
```

## 3. concord

```js
// concord 专用：naive 只留 quic / quic-congestion-control / fingerprint / sni / udp / udp-over-tcp(-version) …
function main(config) {
  const norm = (p) => {
    if (!p || p.type !== 'naive') return;
    const quic = p.quic === true || p.protocol === 'quic';
    p.quic = quic;
    if (quic) {
      let cc = p['quic-congestion-control'] || p['congestion-controller'] || 'cubic';
      if (cc === 'bbr2') cc = 'bbr';   // concord 不支持 bbr2，会 quarantine
      p['quic-congestion-control'] = cc;
    }
    delete p.protocol;
    delete p.ca;
    delete p['congestion-controller'];
    delete p['skip-cert-verify'];
  };

  if (Array.isArray(config.proxies)) config.proxies.forEach(norm);

  const providers = config['proxy-providers'];
  if (providers && typeof providers === 'object') {
    for (const name of Object.keys(providers)) {
      const prov = providers[name];
      if (!prov || typeof prov !== 'object') continue;
      if (Array.isArray(prov.payload)) prov.payload.forEach(norm);
      // http / file provider：concord 不支持 override-expr（会报 “override.override-expr is not supported by this core” 并清空 provider），所以不注入
    }
  }
  return config;
}
```

## 处理后每个核拿到的 naive 节点

| | mihomo | Hako | concord |
|---|---|---|---|
| 传输 | `protocol: quic/https` | `quic: true/false` | `quic: true/false` |
| 拥塞 | — | `congestion-controller: bbr` | `quic-congestion-control: bbr` |
| 证书 | `ca: PEM` | `ca: PEM` | `fingerprint: …` |
| 删掉 | `quic`、`congestion-controller`、`quic-congestion-control`、`fingerprint`、`skip-cert-verify` | `protocol`、`quic-congestion-control`、`fingerprint`、`skip-cert-verify` | `protocol`、`ca`、`congestion-controller`、`skip-cert-verify` |

## 实测

- **mihomo v1.19.36**：用脚本输出生成配置，`-t` 通过；http2 节点和 quic 节点各跑一遍，TCP `curl` 200、UDP DNS 正常；quic 那条 `lsof` 看到的是到 8892 的 UDP。
- **concord v0.1.1**：`concord -t` 两个都是 `{"warnings":[]}`；两个节点 TCP/UDP 都通。
- **Hako**：没法在本机跑它的内核，所以按它自己的 naive 字段清单（`ClashClientUI.bundle/.../FieldCopy`：`quic`、`congestion-controller`、`udp-over-tcp(-version)`、`headers`、`sni`、`ca`、`ech-opts`、`udp`、`tfo` 等）核对，脚本输出里没有清单之外的键，`fingerprint` 已删；`override-expr` 那串在 mihomo 上能解析并让 provider 正常加载出两个 naive 节点（同引擎）。

## 一个前提

concord 的脚本只对 `proxies` 里的内联节点和 inline provider 的 `payload` 生效。如果你的订阅是 `http` / `file` provider，concord 那边节点保持原样——原始节点本来就带 `fingerprint`，concord 能直接用；如果哪天 provider 里只有 `protocol`/`ca`（mihomo 写法），concord 就验不了证书，只能靠源头改成带 `fingerprint` 的写法。三个脚本，各管一个核。每个脚本只保留那个核认的 naive 字段，把别的核的字段删掉；**没有 `skip-cert-verify`**。字段依据是之前那张表和 Hako 自己的 naive 字段清单。

## 1. mihomo

```js
// mihomo 专用：naive 只留 protocol / ca / sni / udp / udp-over-tcp(-version) …
function main(config) {
  const norm = (p) => {
    if (!p || p.type !== 'naive') return;
    const quic = p.quic === true || p.protocol === 'quic';
    p.protocol = quic ? 'quic' : 'https';
    delete p.quic;
    delete p['congestion-controller'];
    delete p['quic-congestion-control'];
    delete p.fingerprint;
    delete p['skip-cert-verify'];
  };

  if (Array.isArray(config.proxies)) config.proxies.forEach(norm);

  const providers = config['proxy-providers'];
  if (providers && typeof providers === 'object') {
    for (const name of Object.keys(providers)) {
      const prov = providers[name];
      if (!prov || typeof prov !== 'object') continue;
      if (Array.isArray(prov.payload)) prov.payload.forEach(norm);
      if (prov.type === 'http' || prov.type === 'file') {
        const o = (prov.override = prov.override || {});
        const list = Array.isArray(o['override-expr']) ? o['override-expr']
                   : (o['override-expr'] = o['override-expr'] ? [o['override-expr']] : []);
        const EXPR = [
          '(select(.type == "naive") | .quic) = (.quic // (.protocol == "quic"))',
          '(select(.type == "naive" and .quic == true) | .protocol) = "quic"',
          '(select(.type == "naive" and .quic != true) | .protocol) = "https"',
          '. |= (select(.type == "naive") | with_entries(select(.key != "quic" and .key != "fingerprint" and .key != "congestion-controller" and .key != "quic-congestion-control" and .key != "skip-cert-verify")))',
        ];
        for (const e of EXPR) if (!list.includes(e)) list.push(e);
      }
    }
  }
  return config;
}
```

## 2. Clash.app (Hako)

```js
// Hako 专用：naive 只留 quic / congestion-controller / ca / sni / udp / udp-over-tcp(-version) …
function main(config) {
  const norm = (p) => {
    if (!p || p.type !== 'naive') return;
    const quic = p.quic === true || p.protocol === 'quic';
    p.quic = quic;
    if (quic) {
      p['congestion-controller'] = p['congestion-controller'] || p['quic-congestion-control'] || 'cubic';
    }
    delete p.protocol;
    delete p['quic-congestion-control'];
    delete p.fingerprint;
    delete p['skip-cert-verify'];
  };

  if (Array.isArray(config.proxies)) config.proxies.forEach(norm);

  const providers = config['proxy-providers'];
  if (providers && typeof providers === 'object') {
    for (const name of Object.keys(providers)) {
      const prov = providers[name];
      if (!prov || typeof prov !== 'object') continue;
      if (Array.isArray(prov.payload)) prov.payload.forEach(norm);
      if (prov.type === 'http' || prov.type === 'file') {
        const o = (prov.override = prov.override || {});
        const list = Array.isArray(o['override-expr']) ? o['override-expr']
                   : (o['override-expr'] = o['override-expr'] ? [o['override-expr']] : []);
        const EXPR = [
          '(select(.type == "naive") | .quic) = (.quic // (.protocol == "quic"))',
          '(select(.type == "naive" and .quic == true) | .congestion-controller) = (.congestion-controller // .quic-congestion-control // "cubic")',
          '. |= (select(.type == "naive") | with_entries(select(.key != "protocol" and .key != "fingerprint" and .key != "quic-congestion-control" and .key != "skip-cert-verify")))',
        ];
        for (const e of EXPR) if (!list.includes(e)) list.push(e);
      }
    }
  }
  return config;
}
```

## 3. concord

```js
// concord 专用：naive 只留 quic / quic-congestion-control / fingerprint / sni / udp / udp-over-tcp(-version) …
function main(config) {
  const norm = (p) => {
    if (!p || p.type !== 'naive') return;
    const quic = p.quic === true || p.protocol === 'quic';
    p.quic = quic;
    if (quic) {
      let cc = p['quic-congestion-control'] || p['congestion-controller'] || 'cubic';
      if (cc === 'bbr2') cc = 'bbr';   // concord 不支持 bbr2，会 quarantine
      p['quic-congestion-control'] = cc;
    }
    delete p.protocol;
    delete p.ca;
    delete p['congestion-controller'];
    delete p['skip-cert-verify'];
  };

  if (Array.isArray(config.proxies)) config.proxies.forEach(norm);

  const providers = config['proxy-providers'];
  if (providers && typeof providers === 'object') {
    for (const name of Object.keys(providers)) {
      const prov = providers[name];
      if (!prov || typeof prov !== 'object') continue;
      if (Array.isArray(prov.payload)) prov.payload.forEach(norm);
      // http / file provider：concord 不支持 override-expr（会报 “override.override-expr is not supported by this core” 并清空 provider），所以不注入
    }
  }
  return config;
}
```

## 处理后每个核拿到的 naive 节点

| | mihomo | Hako | concord |
|---|---|---|---|
| 传输 | `protocol: quic/https` | `quic: true/false` | `quic: true/false` |
| 拥塞 | — | `congestion-controller: bbr` | `quic-congestion-control: bbr` |
| 证书 | `ca: PEM` | `ca: PEM` | `fingerprint: …` |
| 删掉 | `quic`、`congestion-controller`、`quic-congestion-control`、`fingerprint`、`skip-cert-verify` | `protocol`、`quic-congestion-control`、`fingerprint`、`skip-cert-verify` | `protocol`、`ca`、`congestion-controller`、`skip-cert-verify` |

## 实测

- **mihomo v1.19.36**：用脚本输出生成配置，`-t` 通过；http2 节点和 quic 节点各跑一遍，TCP `curl` 200、UDP DNS 正常；quic 那条 `lsof` 看到的是到 8892 的 UDP。
- **concord v0.1.1**：`concord -t` 两个都是 `{"warnings":[]}`；两个节点 TCP/UDP 都通。
- **Hako**：没法在本机跑它的内核，所以按它自己的 naive 字段清单（`ClashClientUI.bundle/.../FieldCopy`：`quic`、`congestion-controller`、`udp-over-tcp(-version)`、`headers`、`sni`、`ca`、`ech-opts`、`udp`、`tfo` 等）核对，脚本输出里没有清单之外的键，`fingerprint` 已删；`override-expr` 那串在 mihomo 上能解析并让 provider 正常加载出两个 naive 节点（同引擎）。

## 一个前提

concord 的脚本只对 `proxies` 里的内联节点和 inline provider 的 `payload` 生效。如果你的订阅是 `http` / `file` provider，concord 那边节点保持原样——原始节点本来就带 `fingerprint`，concord 能直接用；如果哪天 provider 里只有 `protocol`/`ca`（mihomo 写法），concord 就验不了证书，只能靠源头改成带 `fingerprint` 的写法。
