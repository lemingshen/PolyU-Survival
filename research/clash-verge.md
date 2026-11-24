---
icon: cat
layout:
    width: default
    title:
        visible: true
    description:
        visible: true
    tableOfContents:
        visible: true
    outline:
        visible: true
    pagination:
        visible: true
    metadata:
        visible: true
---

# Clash Verge

[Clash Verge](https://www.clashverge.dev/) is a fork of the Clash project that focuses on enhancing the user experience and adding new features to the original Clash proxy tool. It aims to provide a more intuitive interface and improved performance for users who require advanced proxy functionalities.

## 1. Download & Installation

- Visit the [installation page](https://www.clashverge.dev/install.html) to download the latest version of Clash Verge for your operating system (Windows, macOS, Linux).
- Follow the installation instructions provided on the website to set up Clash Verge on your device.

## 2. Import Configuration

- Open Clash Verge after installation.
- Click on the "Profiles" tab in the sidebar.
- Paste the URL I provided into the "Import from URL" field and click "Import".
  <figure><img src="../.gitbook/assets/research/clash/import_config.png" alt=""><figcaption></figcaption></figure>

## 3. Select Preferred Nodes

- Click on the "Proxies" tab to view the list of available proxy nodes.
- Browse through the list and select your preferred nodes by clicking on them based on different rules.
  <figure><img src="../.gitbook/assets/research/clash/select_node.png" alt=""><figcaption></figcaption></figure>
  <figure><img src="../.gitbook/assets/research/clash/select_node2.png" alt=""><figcaption></figcaption></figure>

## 4. Start System Proxy

- Click on the "Home" tab.
- Select a proxy mode on the right panel
    - Rule Mode: Routes traffic based on predefined rules.
    - Global Mode: Routes all traffic through the selected proxy.
    - Direct Mode: Direct use your own network.
- Toggle the "System Proxy" switch to enable system-wide proxying.
  <figure><img src="../.gitbook/assets/research/clash/start_proxy.png" alt=""><figcaption></figcaption></figure>

## 5. Additional Settings (Strongly Recommended)

- **Motivation**: In Hong Kong, we only need proxies for specific services (e.g., OpenAI, Claude). Therefore, I recommend configuring Clash Verge to only route traffic for these services through the proxy, while allowing other traffic to use your own network (our university's network provides 1000 MB bandwidth!!!). This approach optimizes performance and reduces unnecessary load on the proxy servers. Also, the traffic flow consumption (2400 GB per year) can be saved.
- How to customize your configurations:
    - Click on the "Profiles" tab.
    - Right click on the previously imported profile and select "Edit Info"
    - Input "Clash_CN.yaml" in the "Name" field to rename the previously imported profile.
      <figure><img src="../.gitbook/assets/research/clash/rename_config.png" alt=""><figcaption></figcaption></figure>

    - Then, re-import the same configuration URL again and rename it to "Clash_HK.yaml".
    - Next, right click on "Clash_HK.yaml" and select "Edit File".
    - Scroll down and find the `proxy-groups` section.
      <figure><img src="../.gitbook/assets/research/clash/proxy_group.png" alt=""><figcaption></figcaption></figure>

    - Replace all the following part with the following content (last update: Nov 05, 2026):

    ```
    proxy-groups:
        - { name: 手动选择, icon: 'https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/icon/qure/color/Proxy.png', type: select, proxies: [自动选择, '🇩🇪 德国-BGP-01【优化】', '🇺🇸 美国-BGP-05【优化】', '🇺🇸 美国-BGP-06【优化】', '🇺🇸 美国-BGP-07【优化】', '🇺🇸 美国-BGP-08【优化】', '🇺🇸 美国-BGP-09【优化】', '🇺🇳 官网 helloshudong.com|v202611', '🇺🇸 美国-BGP-03【优化】', '🇺🇸 美国-BGP-04【优化】', '🇺🇸 美国-BGP-01【优化】', '🇺🇸 美国-BGP-02【优化】', '🇭🇰 Pro-香港-BGP-SSR-01|v202611', '🇭🇰 Pro-香港-BGP-SSR-02|v202611', '🇭🇰 Pro-香港-BGP-SSR-03|v202611', '🇭🇰 Pro-香港-BGP-04|v202611', '🇭🇰 Pro-香港-BGP-05|v202611', '🇭🇰 Pro-香港-BGP-06|v202611', '🇭🇰 Pro-香港-BGP-07|v202611', '🇭🇰 Pro-香港-BGP-08|v202611', '🇭🇰 Pro-香港-BGP-09|v202611', '🇭🇰 Pro-香港-BGP-10|v202611', '🇭🇰 Pro-香港-BGP-11|v202611', '🇭🇰 Pro-香港-家庭宽带-01|v202611', '🇭🇰 Pro-香港-家庭宽带-02|v202611', '🇭🇰 Pro-香港-家庭宽带-04|v202611', '🇯🇵 Pro-日本-BGP-01|v202611', '🇯🇵 Pro-日本-BGP-02|v202611', '🇯🇵 Pro-日本-BGP-03|v202611', '🇯🇵 Pro-日本-BGP-04|v202611', '🇯🇵 Pro-日本-BGP-05|v202611', '🇯🇵 Pro-日本-BGP-06|v202611', '🇸🇬 Pro-新加坡-BGP-01|v202611', '🇸🇬 Pro-新加坡-BGP-02|v202611', '🇸🇬 Pro-新加坡-BGP-03|v202611', '🇸🇬 Pro-新加坡-BGP-04|v202611', '🇺🇸 Pro-美国-BGP-01|v202611', '🇺🇸 Pro-美国-BGP-02|v202611', '🇺🇸 Pro-美国-BGP-03|v202611', '🇺🇸 Pro-美国-BGP-04|v202611', '🇺🇸 Pro-美国-BGP-05|v202611', '🇺🇸 Pro-美国-家宽-01(5倍率）|v202611', '🇺🇸 Pro-美国-家宽-02(5倍率）|v202611', '🇹🇼 Pro-台湾-BGP-01|v202611', '🇹🇼 Pro-台湾-BGP-02|v202611', '🇹🇼 Pro-台湾-BGP-03|v202611', '🇹🇼 Pro-台湾-家庭宽带-01|v202611', '🇰🇷 Pro-韩国-01|v202611', '🇰🇷 Pro-韩国-02|v202611', '🇰🇷 Pro-韩国-03|v202611', '🇲🇾 马来西亚-Pro-01|v202611', '🇲🇾 马来西亚-Pro-02|v202611', '🇹🇭 泰国-Pro-01|v202611', '🇻🇳 越南-Pro-01|v202611', '🇮🇳 印度-Pro-01|v202611', '🇵🇰 巴基斯坦-Pro-01|v202611', '🇦🇪 迪拜-Pro-01|v202611', '🇹🇷 土耳其-Pro-01|v202611', '🇬🇧 英国-Pro-01|v202611', '🇫🇷 法国-Pro-01|v202611', '🇮🇹 意大利-Pro-01|v202611', '🇨🇭 瑞士-Pro-01|v202611', '🇨🇦 加拿大-Pro-01|v202611', '🇧🇷 巴西-Pro-01|v202611', '🇦🇺 澳大利亚-Pro-01|v202611', '🇭🇰 Basic-香港-BGP-SSR-01|v202611', '🇭🇰 Basic-香港-BGP-SSR-02|v202611', '🇭🇰 Basic-香港-BGP-SSR-03|v202611', '🇭🇰 Basic-香港-BGP-01|v202611', '🇭🇰 Basic-香港-BGP-02|v202611', '🇭🇰 Basic-香港-BGP-03|v202611', '🇭🇰 Basic-香港-BGP-04|v202611', '🇭🇰 Basic-香港-BGP-05|v202611', '🇭🇰 Basic-香港-BGP-06|v202611', '🇭🇰 Basic-香港-BGP-07|v202611', '🇭🇰 Basic-香港-BGP-08|v202611', '🇭🇰 Basic-香港-BGP-09|v202611', '🇭🇰 Basic-香港-家庭宽带-01|v202611', '🇭🇰 Basic-香港-家庭宽带-02|v202611', '🇭🇰 Basic-香港-家庭宽带-03|v202611', '🇯🇵 Basic-日本-BGP-01|v202611', '🇯🇵 Basic-日本-BGP-02|v202611', '🇸🇬 Basic-新加坡-BGP-01|v202611', '🇸🇬 Basic-新加坡-BGP-02|v202611', '🇺🇸 Basic-美国-BGP-01|v202611', '🇺🇸 Basic-美国-BGP-02|v202611', '🇺🇸 Basic-美国-BGP-03|v202611', '🇺🇸 Basic-美国-BGP-04|v202611', '🇺🇸 Basic-美国-BGP-05|v202611', '🇺🇸 Basic-美国-BGP-06|v202611', '🇺🇸 Basic-美国-BGP-07|v202611', '🇹🇼 Basic-台湾-BGP-01|v202611', '🇹🇼 Basic-台湾-家庭宽带-01|v202611', '🇫🇮 Basic-芬兰-BGP-01|v202611'] }
        - { name: Ai+, icon: 'https://raw.githubusercontent.com/HotKids/Rules/master/Quantumult/X/Images/Color/ChatGPT.png', type: select, proxies: [手动选择, '🇩🇪 德国-BGP-01【优化】', '🇺🇸 美国-BGP-05【优化】', '🇺🇸 美国-BGP-06【优化】', '🇺🇸 美国-BGP-07【优化】', '🇺🇸 美国-BGP-08【优化】', '🇺🇸 美国-BGP-09【优化】', '🇺🇳 官网 helloshudong.com|v202611', '🇺🇸 美国-BGP-03【优化】', '🇺🇸 美国-BGP-04【优化】', '🇺🇸 美国-BGP-01【优化】', '🇺🇸 美国-BGP-02【优化】', '🇭🇰 Pro-香港-BGP-SSR-01|v202611', '🇭🇰 Pro-香港-BGP-SSR-02|v202611', '🇭🇰 Pro-香港-BGP-SSR-03|v202611', '🇭🇰 Pro-香港-BGP-04|v202611', '🇭🇰 Pro-香港-BGP-05|v202611', '🇭🇰 Pro-香港-BGP-06|v202611', '🇭🇰 Pro-香港-BGP-07|v202611', '🇭🇰 Pro-香港-BGP-08|v202611', '🇭🇰 Pro-香港-BGP-09|v202611', '🇭🇰 Pro-香港-BGP-10|v202611', '🇭🇰 Pro-香港-BGP-11|v202611', '🇭🇰 Pro-香港-家庭宽带-01|v202611', '🇭🇰 Pro-香港-家庭宽带-02|v202611', '🇭🇰 Pro-香港-家庭宽带-04|v202611', '🇯🇵 Pro-日本-BGP-01|v202611', '🇯🇵 Pro-日本-BGP-02|v202611', '🇯🇵 Pro-日本-BGP-03|v202611', '🇯🇵 Pro-日本-BGP-04|v202611', '🇯🇵 Pro-日本-BGP-05|v202611', '🇯🇵 Pro-日本-BGP-06|v202611', '🇸🇬 Pro-新加坡-BGP-01|v202611', '🇸🇬 Pro-新加坡-BGP-02|v202611', '🇸🇬 Pro-新加坡-BGP-03|v202611', '🇸🇬 Pro-新加坡-BGP-04|v202611', '🇺🇸 Pro-美国-BGP-01|v202611', '🇺🇸 Pro-美国-BGP-02|v202611', '🇺🇸 Pro-美国-BGP-03|v202611', '🇺🇸 Pro-美国-BGP-04|v202611', '🇺🇸 Pro-美国-BGP-05|v202611', '🇺🇸 Pro-美国-家宽-01(5倍率）|v202611', '🇺🇸 Pro-美国-家宽-02(5倍率）|v202611', '🇹🇼 Pro-台湾-BGP-01|v202611', '🇹🇼 Pro-台湾-BGP-02|v202611', '🇹🇼 Pro-台湾-BGP-03|v202611', '🇹🇼 Pro-台湾-家庭宽带-01|v202611', '🇰🇷 Pro-韩国-01|v202611', '🇰🇷 Pro-韩国-02|v202611', '🇰🇷 Pro-韩国-03|v202611', '🇲🇾 马来西亚-Pro-01|v202611', '🇲🇾 马来西亚-Pro-02|v202611', '🇹🇭 泰国-Pro-01|v202611', '🇻🇳 越南-Pro-01|v202611', '🇮🇳 印度-Pro-01|v202611', '🇵🇰 巴基斯坦-Pro-01|v202611', '🇦🇪 迪拜-Pro-01|v202611', '🇹🇷 土耳其-Pro-01|v202611', '🇬🇧 英国-Pro-01|v202611', '🇫🇷 法国-Pro-01|v202611', '🇮🇹 意大利-Pro-01|v202611', '🇨🇭 瑞士-Pro-01|v202611', '🇨🇦 加拿大-Pro-01|v202611', '🇧🇷 巴西-Pro-01|v202611', '🇦🇺 澳大利亚-Pro-01|v202611', '🇭🇰 Basic-香港-BGP-SSR-01|v202611', '🇭🇰 Basic-香港-BGP-SSR-02|v202611', '🇭🇰 Basic-香港-BGP-SSR-03|v202611', '🇭🇰 Basic-香港-BGP-01|v202611', '🇭🇰 Basic-香港-BGP-02|v202611', '🇭🇰 Basic-香港-BGP-03|v202611', '🇭🇰 Basic-香港-BGP-04|v202611', '🇭🇰 Basic-香港-BGP-05|v202611', '🇭🇰 Basic-香港-BGP-06|v202611', '🇭🇰 Basic-香港-BGP-07|v202611', '🇭🇰 Basic-香港-BGP-08|v202611', '🇭🇰 Basic-香港-BGP-09|v202611', '🇭🇰 Basic-香港-家庭宽带-01|v202611', '🇭🇰 Basic-香港-家庭宽带-02|v202611', '🇭🇰 Basic-香港-家庭宽带-03|v202611', '🇯🇵 Basic-日本-BGP-01|v202611', '🇯🇵 Basic-日本-BGP-02|v202611', '🇸🇬 Basic-新加坡-BGP-01|v202611', '🇸🇬 Basic-新加坡-BGP-02|v202611', '🇺🇸 Basic-美国-BGP-01|v202611', '🇺🇸 Basic-美国-BGP-02|v202611', '🇺🇸 Basic-美国-BGP-03|v202611', '🇺🇸 Basic-美国-BGP-04|v202611', '🇺🇸 Basic-美国-BGP-05|v202611', '🇺🇸 Basic-美国-BGP-06|v202611', '🇺🇸 Basic-美国-BGP-07|v202611', '🇹🇼 Basic-台湾-BGP-01|v202611', '🇹🇼 Basic-台湾-家庭宽带-01|v202611', '🇫🇮 Basic-芬兰-BGP-01|v202611'] }
        - { name: 自动选择, icon: 'https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/icon/qure/color/Auto.png', type: url-test, proxies: ['🇩🇪 德国-BGP-01【优化】', '🇺🇸 美国-BGP-05【优化】', '🇺🇸 美国-BGP-06【优化】', '🇺🇸 美国-BGP-07【优化】', '🇺🇸 美国-BGP-08【优化】', '🇺🇸 美国-BGP-09【优化】', '🇺🇳 官网 helloshudong.com|v202611', '🇺🇸 美国-BGP-03【优化】', '🇺🇸 美国-BGP-04【优化】', '🇺🇸 美国-BGP-01【优化】', '🇺🇸 美国-BGP-02【优化】', '🇭🇰 Pro-香港-BGP-SSR-01|v202611', '🇭🇰 Pro-香港-BGP-SSR-02|v202611', '🇭🇰 Pro-香港-BGP-SSR-03|v202611', '🇭🇰 Pro-香港-BGP-04|v202611', '🇭🇰 Pro-香港-BGP-05|v202611', '🇭🇰 Pro-香港-BGP-06|v202611', '🇭🇰 Pro-香港-BGP-07|v202611', '🇭🇰 Pro-香港-BGP-08|v202611', '🇭🇰 Pro-香港-BGP-09|v202611', '🇭🇰 Pro-香港-BGP-10|v202611', '🇭🇰 Pro-香港-BGP-11|v202611', '🇭🇰 Pro-香港-家庭宽带-01|v202611', '🇭🇰 Pro-香港-家庭宽带-02|v202611', '🇭🇰 Pro-香港-家庭宽带-04|v202611', '🇯🇵 Pro-日本-BGP-01|v202611', '🇯🇵 Pro-日本-BGP-02|v202611', '🇯🇵 Pro-日本-BGP-03|v202611', '🇯🇵 Pro-日本-BGP-04|v202611', '🇯🇵 Pro-日本-BGP-05|v202611', '🇯🇵 Pro-日本-BGP-06|v202611', '🇸🇬 Pro-新加坡-BGP-01|v202611', '🇸🇬 Pro-新加坡-BGP-02|v202611', '🇸🇬 Pro-新加坡-BGP-03|v202611', '🇸🇬 Pro-新加坡-BGP-04|v202611', '🇺🇸 Pro-美国-BGP-01|v202611', '🇺🇸 Pro-美国-BGP-02|v202611', '🇺🇸 Pro-美国-BGP-03|v202611', '🇺🇸 Pro-美国-BGP-04|v202611', '🇺🇸 Pro-美国-BGP-05|v202611', '🇺🇸 Pro-美国-家宽-01(5倍率）|v202611', '🇺🇸 Pro-美国-家宽-02(5倍率）|v202611', '🇹🇼 Pro-台湾-BGP-01|v202611', '🇹🇼 Pro-台湾-BGP-02|v202611', '🇹🇼 Pro-台湾-BGP-03|v202611', '🇹🇼 Pro-台湾-家庭宽带-01|v202611', '🇰🇷 Pro-韩国-01|v202611', '🇰🇷 Pro-韩国-02|v202611', '🇰🇷 Pro-韩国-03|v202611', '🇲🇾 马来西亚-Pro-01|v202611', '🇲🇾 马来西亚-Pro-02|v202611', '🇹🇭 泰国-Pro-01|v202611', '🇻🇳 越南-Pro-01|v202611', '🇮🇳 印度-Pro-01|v202611', '🇵🇰 巴基斯坦-Pro-01|v202611', '🇦🇪 迪拜-Pro-01|v202611', '🇹🇷 土耳其-Pro-01|v202611', '🇬🇧 英国-Pro-01|v202611', '🇫🇷 法国-Pro-01|v202611', '🇮🇹 意大利-Pro-01|v202611', '🇨🇭 瑞士-Pro-01|v202611', '🇨🇦 加拿大-Pro-01|v202611', '🇧🇷 巴西-Pro-01|v202611', '🇦🇺 澳大利亚-Pro-01|v202611', '🇭🇰 Basic-香港-BGP-SSR-01|v202611', '🇭🇰 Basic-香港-BGP-SSR-02|v202611', '🇭🇰 Basic-香港-BGP-SSR-03|v202611', '🇭🇰 Basic-香港-BGP-01|v202611', '🇭🇰 Basic-香港-BGP-02|v202611', '🇭🇰 Basic-香港-BGP-03|v202611', '🇭🇰 Basic-香港-BGP-04|v202611', '🇭🇰 Basic-香港-BGP-05|v202611', '🇭🇰 Basic-香港-BGP-06|v202611', '🇭🇰 Basic-香港-BGP-07|v202611', '🇭🇰 Basic-香港-BGP-08|v202611', '🇭🇰 Basic-香港-BGP-09|v202611', '🇭🇰 Basic-香港-家庭宽带-01|v202611', '🇭🇰 Basic-香港-家庭宽带-02|v202611', '🇭🇰 Basic-香港-家庭宽带-03|v202611', '🇯🇵 Basic-日本-BGP-01|v202611', '🇯🇵 Basic-日本-BGP-02|v202611', '🇸🇬 Basic-新加坡-BGP-01|v202611', '🇸🇬 Basic-新加坡-BGP-02|v202611', '🇺🇸 Basic-美国-BGP-01|v202611', '🇺🇸 Basic-美国-BGP-02|v202611', '🇺🇸 Basic-美国-BGP-03|v202611', '🇺🇸 Basic-美国-BGP-04|v202611', '🇺🇸 Basic-美国-BGP-05|v202611', '🇺🇸 Basic-美国-BGP-06|v202611', '🇺🇸 Basic-美国-BGP-07|v202611', '🇹🇼 Basic-台湾-BGP-01|v202611', '🇹🇼 Basic-台湾-家庭宽带-01|v202611', '🇫🇮 Basic-芬兰-BGP-01|v202611'], tolerance: 20, lazy: true, url: 'http://www.gstatic.com/generate_204', interval: 300 }
    rule-providers:
        Local-LAN: { type: http, behavior: classical, path: ./providers/rule/Local-LAN.yaml, url: https://wechat.frank-extend-jacques-oss.best/LM-Firefly/Rules/master/Clash-RuleSet-Classical/Special/Local-LAN.yaml, interval: 21600 }
        OpenAI: { type: http, behavior: classical, path: ./providers/rule/OpenAI.yaml, url: https://wechat.frank-extend-jacques-oss.best/LM-Firefly/Rules/master/Clash-RuleSet-Classical/PROXY/OpenAI.yaml, interval: 21600 }
        Claude: { type: http, behavior: classical, path: ./providers/rule/Claude.yaml, url: https://wechat.frank-extend-jacques-oss.best/ACL4SSR/ACL4SSR/master/Clash/Providers/Ruleset/Claude.yaml, interval: 21600 }

    rules:
        # 基础与局域网直连
        - 'RULE-SET,Local-LAN,DIRECT'
        - 'GEOIP,LAN,DIRECT'

        # 防止 WebRTC IP 泄露
        - 'DOMAIN-KEYWORD,stun,REJECT'
        - 'DOMAIN-KEYWORD,webrtc,REJECT'
        - 'DST-PORT,3478,REJECT'

        # 仅对 AI Studio 与 Gemini API 阻断 QUIC (UDP 443)，不影响正常 Google / YouTube 直连速度 (仅限 Mihomo / Clash Meta 内核)
        - 'AND,((DST-PORT,443),(NETWORK,UDP),(DOMAIN-SUFFIX,aistudio.google.com)),REJECT'
        - 'AND,((DST-PORT,443),(NETWORK,UDP),(DOMAIN-SUFFIX,generativelanguage.googleapis.com)),REJECT'
        - 'AND,((DST-PORT,443),(NETWORK,UDP),(DOMAIN-SUFFIX,alkalimakersuite-pa.clients6.google.com)),REJECT'
        - 'AND,((DST-PORT,443),(NETWORK,UDP),(DOMAIN-SUFFIX,ai.google.dev)),REJECT'

        # Claude
        - 'RULE-SET,Claude,Ai+'
        - 'DOMAIN-KEYWORD,anthropic,Ai+'
        - 'DOMAIN-KEYWORD,claude-code,Ai+'
        - 'DOMAIN-KEYWORD,cowork,Ai+'
        - 'DOMAIN-KEYWORD,claude,Ai+'
        - 'DOMAIN-SUFFIX,anthropic.com,Ai+'
        - 'DOMAIN-SUFFIX,claude.ai,Ai+'
        - 'DOMAIN-KEYWORD,cdn.anthropic.com,Ai+'
        - 'DOMAIN-SUFFIX,claudeusercontent.com,Ai+'

        # OpenAI
        - 'RULE-SET,OpenAI,Ai+'
        - 'DOMAIN-KEYWORD,openai,Ai+'
        - 'DOMAIN-SUFFIX,openai.com,Ai+'
        - 'DOMAIN-SUFFIX,chatgpt.com,Ai+'
        - 'DOMAIN-SUFFIX,oaistatic.com,Ai+'
        - 'DOMAIN-SUFFIX,oaiusercontent.com,Ai+'
        - 'DOMAIN-SUFFIX,openaiapi-site.azureedge.net,Ai+' # 开发者平台与文档

        # ChatGPT 高级语音模式 / 实时音视频流 (Voice & Realtime API)
        - 'DOMAIN-SUFFIX,livekit.cloud,Ai+' # 语音模式核心
        - 'DOMAIN-SUFFIX,turn.livekit.cloud,Ai+' # 语音模式穿透

        # Gemini API & Google AI Studio (香港精简专用规则)
        - 'DOMAIN-SUFFIX,generativelanguage.googleapis.com,Ai+'            # Gemini API 核心接口
        - 'DOMAIN-SUFFIX,aistudio.google.com,Ai+'                          # Google AI Studio 网页端
        - 'DOMAIN-SUFFIX,aistudio.withgoogle.com,Ai+'                      # AI Studio 关联域名
        - 'DOMAIN-SUFFIX,makersuite.google.com,Ai+'                        # 旧版 AI Studio 重定向
        - 'DOMAIN-SUFFIX,ai.google.dev,Ai+'                                # Gemini API 文档与开发者入口
        - 'DOMAIN-SUFFIX,generativeai.google,Ai+'                          # Google Generative AI
        - 'DOMAIN-SUFFIX,aistudio-pa.clients6.google.com,Ai+'              # AI Studio 后端接口
        - 'DOMAIN-SUFFIX,aistudio-pa.googleapis.com,Ai+'                   # AI Studio 后端接口
        - 'DOMAIN-SUFFIX,alkalicore-pa.clients6.google.com,Ai+'            # AI Studio 核心配置 RPC
        - 'DOMAIN-SUFFIX,alkalimakersuite-pa.clients6.google.com,Ai+'      # AI Studio 推理与密钥管理 RPC
        - 'DOMAIN-SUFFIX,webchannel-alkalimakersuite-pa.clients6.google.com,Ai+' # AI Studio 流式输出通道
        - 'DOMAIN-SUFFIX,developerprofiles-pa.googleapis.com,Ai+'          # 开发者资料校验
        - 'DOMAIN-SUFFIX,proactivebackend-pa.googleapis.com,Ai+'           # 后端辅助接口
        - 'DOMAIN-SUFFIX,usercontent.goog,Ai+'                             # AI Studio Build 预览沙盒
        - 'DOMAIN-KEYWORD,generativelanguage,Ai+'
        - 'DOMAIN-KEYWORD,alkalimakersuite,Ai+'
        - 'DOMAIN-KEYWORD,alkalicore,Ai+'
        - 'DOMAIN-KEYWORD,aistudio,Ai+'
        - 'DOMAIN-KEYWORD,makersuite,Ai+'

        # Gemini Notebook / NotebookLM (香港地区仍受限)
        - 'DOMAIN-SUFFIX,notebook.google.com,Ai+'
        - 'DOMAIN-SUFFIX,notebooklm.google.com,Ai+'
        - 'DOMAIN-SUFFIX,notebooklm.google,Ai+'

        - 'MATCH,DIRECT'
    ```

    - Then, right click on the "Clash_HK.yaml" profile and modify the "Update Interval" to a very very very large number. Otherwise, the rules will be overwritten during automatic updates.
      <figure><img src="../.gitbook/assets/research/clash/update_interval.png" alt=""><figcaption></figcaption></figure>

- As such, in Hong Kong, you can keep the proxy on the moment you start your PC. Only network traffics related to those domains listed in the rules will be routed through the proxy, while all other traffics will use your own network directly.
- You can freely adjust the node you like in the "🎬ai" section.
- In Hong Kong, you can choose the "Clash_HK.yaml" profile, while in China, you can switch to the "Clash_CN.yaml" profile to enjoy unrestricted internet access.
- Finally, change the system settings to make Clash Verge start automatically when your computer boots up:
  <figure><img src="../.gitbook/assets/research/clash/system_setting.png" alt=""><figcaption></figcaption></figure>

- For windows users, please exempt all UWP processes from the proxy. Click on "Settings", scroll down, and find "Open UWP tool". Select all and click "Exempt All" and "Save Changes".
  <figure><img src="../.gitbook/assets/research/clash/uwp.png" alt=""><figcaption></figcaption></figure>
  <figure><img src="../.gitbook/assets/research/clash/uwp_exempt.png" alt=""><figcaption></figcaption></figure>

{% hint style="danger" %}

# Important

If you may use OpenAI or other AI tools in Windows Terminal, you MUST NOT exempt it. For example,

<figure><img src="../.gitbook/assets/research/clash/no_exempt.png" alt=""><figcaption></figcaption></figure>

It is strongly recommend to update the Clash Verge to the latest version to ensure stable operation.

<figure><img src="../.gitbook/assets/research/clash/clash_update.png" alt=""><figcaption></figcaption></figure>
{% endhint %}

## 6. Setup on Mobile Devices

- For IOS devices, Shadowrocket is recommended. You can download Shadowrocket from the App Store (non-China region): [https://apps.apple.com/ca/app/shadowrocket/id932747118](https://apps.apple.com/ca/app/shadowrocket/id932747118)
- For Android devices, FClash is recommended. You can download it from here: [https://flclash.cc/en/download](https://flclash.cc/en/download)
- Import configurations (Shadowrocket example):
    - Click "Config".
    - Click the "+" button at the top right corner.
    - Input the configuration URL I provided and click "Download".
      <figure><img src="../.gitbook/assets/research/clash/shadow.png" alt="" width="300pt"><figcaption></figcaption></figure>

- Click "Home", select a node, and toggle the switch (on the top) to start the proxy.

{% hint style="warning" %}
**I strongly recommend using nodes whose names start with "Pro-".**

To visit Google Scholar, nodes whose names contain "家庭宽带" should be selected.
{% endhint %}
