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

    - Replace all the following part with the following content (last update: Dec 28, 2026):

    ```
    proxy-groups:
      - { name: 🎬ai, type: select, proxies: ['🇩🇪 德国-BGP-03【优化】', '🇩🇪 德国-BGP-04【优化】', '🇩🇪 德国-BGP-01【优化】', '🇩🇪 德国-BGP-02【优化】', '🇺🇸 美国-BGP-05【优化】', '🇺🇸 美国-BGP-06【优化】', '🇺🇸 美国-BGP-07【优化】', '🇺🇸 美国-BGP-08【优化】', '🇺🇸 美国-BGP-09【优化】', '🇺🇳 官网 helloshudong.com|v202611', '🇺🇸 美国-BGP-03【优化】', '🇺🇸 美国-BGP-04【优化】', '🇺🇸 美国-BGP-01【优化】', '🇺🇸 美国-BGP-02【优化】', '🇯🇵 Pro-日本-BGP-01|v202611', '🇯🇵 Pro-日本-BGP-02|v202611', '🇯🇵 Pro-日本-BGP-03|v202611', '🇯🇵 Pro-日本-BGP-04|v202611', '🇯🇵 Pro-日本-BGP-05|v202611', '🇯🇵 Pro-日本-BGP-06|v202611', '🇸🇬 Pro-新加坡-BGP-01|v202611', '🇸🇬 Pro-新加坡-BGP-02|v202611', '🇸🇬 Pro-新加坡-BGP-03|v202611', '🇸🇬 Pro-新加坡-BGP-04|v202611', '🇺🇸 Pro-美国-BGP-01|v202611', '🇺🇸 Pro-美国-BGP-02|v202611', '🇺🇸 Pro-美国-BGP-03|v202611', '🇺🇸 Pro-美国-BGP-04|v202611', '🇺🇸 Pro-美国-BGP-05|v202611', '🇺🇸 Pro-美国-BGP-06', '🇺🇸 Pro-美国-BGP-07', '🇺🇸 Pro-美国-BGP-08', '🇺🇸 Pro-美国-BGP-09', '🇺🇸 Pro-美国-BGP-10', '🇺🇸 Pro-美国-BGP-11', '🇺🇸 Pro-美国-家宽-01(5倍率）|v202611', '🇺🇸 Pro-美国-家宽-02(5倍率）|v202611', '🇹🇼 Pro-台湾-BGP-01|v202611', '🇹🇼 Pro-台湾-BGP-02|v202611', '🇹🇼 Pro-台湾-BGP-03|v202611', '🇹🇼 Pro-台湾-家庭宽带-01|v202611', '🇰🇷 Pro-韩国-01|v202611', '🇰🇷 Pro-韩国-02|v202611', '🇰🇷 Pro-韩国-03|v202611', '🇲🇾 马来西亚-Pro-01|v202611', '🇲🇾 马来西亚-Pro-02|v202611', '🇹🇭 泰国-Pro-01|v202611', '🇻🇳 越南-Pro-01|v202611', '🇮🇳 印度-Pro-01|v202611', '🇦🇪 迪拜-Pro-01|v202611', '🇹🇷 土耳其-Pro-01|v202611', '🇬🇧 英国-Pro-01|v202611', '🇫🇷 法国-Pro-01|v202611', '🇮🇹 意大利-Pro-01|v202611', '🇨🇭 瑞士-Pro-01|v202611', '🇨🇦 加拿大-Pro-01|v202611', '🇧🇷 巴西-Pro-01|v202611', '🇦🇺 澳大利亚-Pro-01|v202611', '🇯🇵 Basic-日本-BGP-01|v202611', '🇯🇵 Basic-日本-BGP-02|v202611', '🇸🇬 Basic-新加坡-BGP-01|v202611', '🇸🇬 Basic-新加坡-BGP-02|v202611', '🇺🇸 Basic-美国-BGP-01|v202611', '🇺🇸 Basic-美国-BGP-02|v202611', '🇺🇸 Basic-美国-BGP-03|v202611', '🇺🇸 Basic-美国-BGP-04|v202611', '🇺🇸 Basic-美国-BGP-05|v202611', '🇺🇸 Basic-美国-BGP-06|v202611', '🇺🇸 Basic-美国-BGP-07|v202611', '🇺🇸 Basic-美国-BGP-08', '🇺🇸 Basic-美国-BGP-09', '🇺🇸 Basic-美国-BGP-10', '🇺🇸 Basic-美国-BGP-11', '🇺🇸 Basic-美国-BGP-12', '🇺🇸 Basic-美国-BGP-13', '🇹🇼 Basic-台湾-BGP-01|v202611', '🇹🇼 Basic-台湾-家庭宽带-01|v202611', '🇫🇮 Basic-芬兰-BGP-01|v202611'] }
    rules:
      - 'DOMAIN,sub-2025.gwshudong.lol,DIRECT'
      - 'DOMAIN-SUFFIX,smtp,DIRECT'
      - 'DOMAIN-KEYWORD,aria2,DIRECT'
      - 'DOMAIN-SUFFIX,anthropic.com,🎬ai'
      - 'DOMAIN-SUFFIX,claude.ai,🎬ai'
      - 'DOMAIN-SUFFIX,claude.com,🎬ai'
      - 'DOMAIN-SUFFIX,claude.dev,🎬ai'
      - 'DOMAIN-SUFFIX,clau.de,🎬ai'
      - 'DOMAIN-SUFFIX,claudeusercontent.com,🎬ai'
      - 'DOMAIN-SUFFIX,claudemcpclient.com,🎬ai'
      - 'DOMAIN-SUFFIX,claudemcpcontent.com,🎬ai'
      - 'DOMAIN,servd-anthropic-website.b-cdn.net,🎬ai'
      - 'DOMAIN-SUFFIX,openai.com,🎬ai'
      - 'DOMAIN-SUFFIX,openai.org,🎬ai'
      - 'DOMAIN-SUFFIX,chatgpt.com,🎬ai'
      - 'DOMAIN-SUFFIX,chatgpt.site,🎬ai'
      - 'DOMAIN-SUFFIX,chat.com,🎬ai'
      - 'DOMAIN-SUFFIX,sora.com,🎬ai'
      - 'DOMAIN-SUFFIX,crixet.com,🎬ai'
      - 'DOMAIN-SUFFIX,ai.com,🎬ai'
      - 'DOMAIN-SUFFIX,oaistatic.com,🎬ai'
      - 'DOMAIN-SUFFIX,oaiusercontent.com,🎬ai'
      - 'DOMAIN-SUFFIX,oaistatsig.com,🎬ai'
      - 'DOMAIN-SUFFIX,openai.com.cdn.cloudflare.net,🎬ai'
      - 'DOMAIN-SUFFIX,openaiapi-site.azureedge.net,🎬ai'
      - 'DOMAIN,openaiassets.blob.core.windows.net,🎬ai'
      - 'DOMAIN,openaicom-api-bdcpf8c6d2e9atf6.z01.azurefd.net,🎬ai'
      - 'DOMAIN,openaicom.imgix.net,🎬ai'
      - 'DOMAIN,openaicomproductionae4b.blob.core.windows.net,🎬ai'
      - 'DOMAIN,production-openaicom-storage.azureedge.net,🎬ai'
      - 'DOMAIN-KEYWORD,chatgpt-async-webps-prod,🎬ai'
      - 'DOMAIN-SUFFIX,chatgpt.livekit.cloud,🎬ai'
      - 'DOMAIN-SUFFIX,host.livekit.cloud,🎬ai'
      - 'DOMAIN-SUFFIX,turn.livekit.cloud,🎬ai'

      # 防止 WebRTC IP 泄露
      - 'DOMAIN-KEYWORD,stun,REJECT'
      - 'DOMAIN-KEYWORD,webrtc,REJECT'
      - 'DST-PORT,3478,REJECT'

      # 仅对 AI Studio 与 Gemini API 阻断 QUIC (UDP 443)，不影响正常 Google / YouTube 直连度 (仅限 Mihomo / Clash Meta 内核)
      - 'AND,((DST-PORT,443),(NETWORK,UDP),(DOMAIN-SUFFIX,aistudio.google.com)),REJECT'
      - 'AND,((DST-PORT,443),(NETWORK,UDP),(DOMAIN-SUFFIX,generativelanguage.googleapiscom)),REJECT'
      - 'AND,((DST-PORT,443),(NETWORK,UDP),(DOMAIN-SUFFIX,alkalimakersuite-pa.clients6google.com)),REJECT'
      - 'AND,((DST-PORT,443),(NETWORK,UDP),(DOMAIN-SUFFIX,ai.google.dev)),REJECT'

      # Claude
      - 'DOMAIN-KEYWORD,anthropic,🎬ai'
      - 'DOMAIN-KEYWORD,claude-code,🎬ai'
      - 'DOMAIN-KEYWORD,cowork,🎬ai'
      - 'DOMAIN-KEYWORD,claude,🎬ai'
      - 'DOMAIN-SUFFIX,anthropic.com,🎬ai'
      - 'DOMAIN-SUFFIX,claude.ai,🎬ai'
      - 'DOMAIN-KEYWORD,cdn.anthropic.com,🎬ai'
      - 'DOMAIN-SUFFIX,claudeusercontent.com,🎬ai'

      # OpenAI
      - 'DOMAIN-KEYWORD,openai,🎬ai'
      - 'DOMAIN-SUFFIX,openai.com,🎬ai'
      - 'DOMAIN-SUFFIX,chatgpt.com,🎬ai'
      - 'DOMAIN-SUFFIX,oaistatic.com,🎬ai'
      - 'DOMAIN-SUFFIX,oaiusercontent.com,🎬ai'
      - 'DOMAIN-SUFFIX,openaiapi-site.azureedge.net,🎬ai' # 开发者平台与文档

      # ChatGPT 高级语音模式 / 实时音视频流 (Voice & Realtime API)
      - 'DOMAIN-SUFFIX,livekit.cloud,🎬ai' # 语音模式核心
      - 'DOMAIN-SUFFIX,turn.livekit.cloud,🎬ai' # 语音模式穿透

      # Gemini API & Google AI Studio (香港精简专用规则)
      - 'DOMAIN-SUFFIX,generativelanguage.googleapis.com,🎬ai'            # Gemini API 核接口
      - 'DOMAIN-SUFFIX,aistudio.google.com,🎬ai'                          # Google AIStudio 网页端
      - 'DOMAIN-SUFFIX,aistudio.withgoogle.com,🎬ai'                      # AI Studio 关域名
      - 'DOMAIN-SUFFIX,makersuite.google.com,🎬ai'                        # 旧版 AI Studio重定向
      - 'DOMAIN-SUFFIX,ai.google.dev,🎬ai'                                # Gemini API 文与开发者入口
      - 'DOMAIN-SUFFIX,generativeai.google,🎬ai'                          # GoogleGenerative AI
      - 'DOMAIN-SUFFIX,aistudio-pa.clients6.google.com,🎬ai'              # AI Studio 后接口
      - 'DOMAIN-SUFFIX,aistudio-pa.googleapis.com,🎬ai'                   # AI Studio 后接口
      - 'DOMAIN-SUFFIX,alkalicore-pa.clients6.google.com,🎬ai'            # AI Studio 核配置 RPC
      - 'DOMAIN-SUFFIX,alkalimakersuite-pa.clients6.google.com,🎬ai'      # AI Studio 推与密钥管理 RPC
      - 'DOMAIN-SUFFIX,webchannel-alkalimakersuite-pa.clients6.google.com,🎬ai' # AIStudio 流式输出通道
      - 'DOMAIN-SUFFIX,developerprofiles-pa.googleapis.com,🎬ai'          # 开发者资料校验
      - 'DOMAIN-SUFFIX,proactivebackend-pa.googleapis.com,🎬ai'           # 后端辅助接口
      - 'DOMAIN-SUFFIX,usercontent.goog,🎬ai'                             # AI StudioBuild 预览沙盒
      - 'DOMAIN-KEYWORD,generativelanguage,🎬ai'
      - 'DOMAIN-KEYWORD,alkalimakersuite,🎬ai'
      - 'DOMAIN-KEYWORD,alkalicore,🎬ai'
      - 'DOMAIN-KEYWORD,aistudio,🎬ai'
      - 'DOMAIN-KEYWORD,makersuite,🎬ai'

      # Gemini Notebook / NotebookLM (香港地区仍受限)
      - 'DOMAIN-SUFFIX,notebook.google.com,🎬ai'
      - 'DOMAIN-SUFFIX,notebooklm.google.com,🎬ai'
      - 'DOMAIN-SUFFIX,notebooklm.google,🎬ai'

      - 'IP-CIDR,192.168.0.0/16,DIRECT'
      - 'IP-CIDR,10.0.0.0/8,DIRECT'
      - 'IP-CIDR,172.16.0.0/12,DIRECT'
      - 'IP-CIDR,127.0.0.0/8,DIRECT'
      - 'IP-CIDR,100.64.0.0/10,DIRECT'
      - 'IP-CIDR,169.254.0.0/16,DIRECT'
      - 'IP-CIDR,224.0.0.0/4,DIRECT'
      - 'IP-CIDR,255.255.255.255/32,DIRECT'
      - 'IP-CIDR6,::1/128,DIRECT'
      - 'IP-CIDR6,fc00::/7,DIRECT'
      - 'IP-CIDR6,fe80::/10,DIRECT'
      - 'IP-CIDR6,ff00::/8,DIRECT'
      - 'IP-CIDR,119.28.28.28/32,DIRECT,no-resolve'
      - 'GEOIP,CN,DIRECT'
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
