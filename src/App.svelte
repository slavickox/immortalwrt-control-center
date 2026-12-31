<script lang="ts">
  import LuciOverview from './LuciOverview.svelte'
  import {
    Activity, Bell, ChevronDown, ChevronRight, CircleHelp, Cpu, Eye, PanelsTopLeft,
    EyeOff, Globe2, HardDrive, LayoutDashboard, LockKeyhole, Menu,
    Monitor, Moon, Network, Router, Search, Settings, Shield,
    SlidersHorizontal, Smartphone, Sun, Thermometer, Users, Wifi,
    RefreshCw, Cable, Check, Gauge, Radio
  } from '@lucide/svelte'

  type Page = 'dashboard' | 'luci' | 'wifi' | 'network' | 'clients' | 'qos' | 'firewall' | 'services' | 'system'
  let activePage = $state<Page>('dashboard')
  let dark = $state(true)
  let mobileMenu = $state(false)
  let profileOpen = $state(false)
  let profilePasswordOpen = $state(false)
  let showPassword = $state(false)
  let saved = $state(false)
  let band24 = $state(true)
  let band5 = $state(true)
  let ssid24 = $state('Immortal_2G')
  let ssid5 = $state('Immortal_5G')
  let password = $state('change-this-password')
  let security24 = $state('WPA2/WPA3')
  let security5 = $state('WPA2/WPA3')
  let channel24 = $state('Auto (1)')
  let channel5 = $state('Auto (36)')
  let width24 = $state('20 MHz')
  let width5 = $state('80 MHz')
  let qosEnabled = $state(true)
  let firewallEnabled = $state(true)
  let dhcpEnabled = $state(true)
  let dnsEnabled = $state(true)
  let ntpEnabled = $state(true)
  let upnpEnabled = $state(false)
  let localNotice = $state('')
  let wifiTab = $state('main')
  let firewallTab = $state('forwards')
  let wanProtocol = $state('dhcp')
  let wanIp = $state('10.10.248.113')
  let wanMask = $state('255.255.255.252')
  let wanGateway = $state('10.10.248.114')
  let wanDns = $state('auto')
  let guestEnabled = $state(false)
  let guestSsid = $state('Immortal-Guest')
  let guestIsolation = $state(true)
  let wpsEnabled = $state(false)
  let sshEnabled = $state(true)
  let sshPort = $state('22')
  let sshLanOnly = $state('true')
  let sysHostname = $state('ImmortalWrt')
  let sysTimezone = $state('Europe/Warsaw')
  let sysLanguage = $state('pl')
  let ntpServers = $state('0.openwrt.pool.ntp.org 1.openwrt.pool.ntp.org')
  let adminPassword = $state('')
  let adminPasswordConfirm = $state('')
  let forwardName = $state('Web HTTPS')
  let forwardProtocol = $state('TCP')
  let forwardExternal = $state('443')
  let forwardInternal = $state('443')
  let forwardHost = $state('192.168.1.10')
  let forwardEnabled = $state(true)

  const mobileNav = [{ id: "dashboard", label: "Start", icon: LayoutDashboard }, { id: "network", label: "Sieć", icon: Network }, { id: "wifi", label: "Wi-Fi", icon: Wifi }, { id: "clients", label: "Urządzenia", icon: Users }, { id: "system", label: "Więcej", icon: Menu }] as const

  const nav = [
    { id: 'dashboard', label: 'Pulpit', icon: LayoutDashboard },
    { id: 'luci', label: 'Centrum LuCI', icon: PanelsTopLeft },
    { id: 'network', label: 'Sieć', icon: Network },
    { id: 'wifi', label: 'Wi-Fi', icon: Wifi },
    { id: 'clients', label: 'Klienci', icon: Users },
    { id: 'qos', label: 'QoS', icon: Gauge },
    { id: 'firewall', label: 'Firewall', icon: Shield },
    { id: 'services', label: 'Usługi', icon: SlidersHorizontal },
    { id: 'system', label: 'System', icon: Settings },
  ] as const

  function saveWifi() {
    saved = true
    setTimeout(() => saved = false, 2600)
  }
</script>

<svelte:head>
  <title>ImmortalWrt Control Center</title>
  <meta name="description" content="Modern router management for ImmortalWrt" />
  <meta name="theme-color" content="#111019" />
</svelte:head>

<div class={['app-shell', !dark && 'light']}>
  <aside class={['sidebar', mobileMenu && 'open']}>
    <div class="brand">
      <div class="brand-mark"><Router size={22} strokeWidth={2.2} /></div>
      <div><strong>ImmortalWrt</strong><span>CONTROL CENTER</span></div>
      <button class="mobile-close" onclick={() => mobileMenu = false}><ChevronRight size={18}/></button>
    </div>
    <div class="device-pill">
      <div class="device-icon"><Router size={19}/></div>
      <div><strong>Archer C2 v3</strong><span><i class="online-dot"></i> Urządzenie online</span></div>

    </div>
    <div class="nav-caption">ZARZĄDZANIE</div>
    <nav>
      {#each nav as item}
        <button class={['nav-item', activePage === item.id && 'active']} onclick={() => { activePage = item.id; mobileMenu = false }}>
          <item.icon size={18} strokeWidth={1.8}/>
          <span>{item.label}</span>
          {#if item.id === 'clients'}<span class="nav-count">7</span>{/if}
        </button>
      {/each}
    </nav>
    <div class="sidebar-bottom">
      <div class="nav-caption">SYSTEM</div>
      <button class="nav-item"><CircleHelp size={18}/><span>Pomoc i dokumentacja</span></button>
      <div class="sidebar-foot"><span class="version-dot"></span><span>ImmortalWrt 25.12 SNAPSHOT</span></div>
    </div>
  </aside>

  {#if mobileMenu}<button class="scrim" aria-label="Zamknij menu" onclick={() => mobileMenu = false}></button>{/if}

  <main class="main">
    <header class="topbar">
      <div class="top-left">
        <button class="icon-btn mobile-menu" onclick={() => mobileMenu = true}><Menu size={19}/></button>
        <div class="breadcrumb"><span>Archer C2 v3</span><ChevronRight size={14}/><strong>{nav.find(n => n.id === activePage)?.label}</strong></div>
      </div>
      <div class="top-actions">
        <div class="online-status"><i class="online-dot"></i> Wszystko działa</div>
        <button class="icon-btn" aria-label="Szukaj"><Search size={18}/></button>
        <button class="icon-btn" aria-label="Powiadomienia"><Bell size={18}/><b class="notification-dot"></b></button>
        <button class="icon-btn" aria-label="Zmień motyw" onclick={() => dark = !dark}>{#if dark}<Sun size={18}/>{:else}<Moon size={18}/>{/if}</button>
        <button class="avatar profile-trigger" aria-label="Profil administratora" onclick={() => profileOpen = !profileOpen}>A</button>
        {#if profileOpen}<div class="profile-menu"><div class="profile-heading"><span class="avatar">A</span><div><strong>Administrator</strong><small>Archer C2 v3</small></div></div><button onclick={() => { profilePasswordOpen = true; profileOpen = false }}><LockKeyhole size={16}/> Zmień hasło administratora</button><button onclick={() => dark = !dark}><Moon size={16}/> Zmień wygląd</button></div>{/if}
      </div>
    </header>

    <nav class="mobile-dock" aria-label="Nawigacja główna">{#each mobileNav as item}<button class:active={activePage === item.id} onclick={() => activePage = item.id}><item.icon size={19}/><span>{item.label}</span></button>{/each}</nav>
    <div class="content">
      {#if activePage === 'luci'}
        <LuciOverview />
      {:else if activePage === 'dashboard'}
        <section class="welcome-row">
          <div><div class="eyebrow"><span class="eyebrow-line"></span> CENTRUM ZARZĄDZANIA</div><h1>Witaj z powrotem.</h1><p>Oto aktualny stan Twojej sieci domowej.</p></div>
          <button class="secondary-btn"><RefreshCw size={15}/> Odśwież dane</button>
        </section>
        <section class="hero-card">
          <div class="hero-glow"></div>
          <div class="hero-copy"><div class="hero-tag"><span></span> ROUTER GŁÓWNY</div><h2>Twoja sieć.<br/><em>Pod pełną kontrolą.</em></h2><p>TP-Link Archer C2 v3 · Qualcomm Atheros QCA9563</p><div class="hero-meta"><span><Check size={14}/> System aktualny</span><span><Activity size={14}/> Uptime: 2 dni, 14 godz.</span></div></div>
          <div class="router-art"><div class="router-halo"></div><Router size={120} strokeWidth={0.8}/><div class="router-lights"><i></i><i></i><i></i><i></i></div></div>
          <div class="hero-side"><span class="side-label">STATUS POŁĄCZENIA</span><strong><i class="online-dot"></i> Online</strong><span>WAN · DHCP</span><span class="ip-address">10.10.248.113</span></div>
        </section>

        <section class="metric-grid">
          <article class="metric-card"><div class="metric-head"><span>Procesor</span><span class="metric-icon purple"><Cpu size={17}/></span></div><div class="metric-value">12<small>%</small></div><div class="metric-foot"><span>QCA9563 · 1 rdzeń</span><span class="trend good">Niski</span></div><div class="mini-bars purple-bars"><i style="height:25%"></i><i style="height:40%"></i><i style="height:32%"></i><i style="height:62%"></i><i style="height:43%"></i><i style="height:30%"></i><i style="height:49%"></i><i style="height:35%"></i><i style="height:28%"></i><i style="height:42%"></i><i style="height:32%"></i><i style="height:25%"></i></div></article>
          <article class="metric-card"><div class="metric-head"><span>Pamięć RAM</span><span class="metric-icon blue"><Activity size={17}/></span></div><div class="metric-value">45<small>%</small></div><div class="metric-foot"><span>25,9 / 57,2 MB</span><span class="trend good">Stabilnie</span></div><div class="progress"><i style="width:45%;background:#4aa8ff"></i></div></article>
          <article class="metric-card"><div class="metric-head"><span>Pamięć flash</span><span class="metric-icon green"><HardDrive size={17}/></span></div><div class="metric-value">29<small>%</small></div><div class="metric-foot"><span>244 / 832 KB overlay</span><span class="trend good">W normie</span></div><div class="progress"><i style="width:29%;background:#45d59a"></i></div></article>
          <article class="metric-card"><div class="metric-head"><span>Temperatura</span><span class="metric-icon orange"><Thermometer size={17}/></span></div><div class="metric-value">—<small>°C</small></div><div class="metric-foot"><span>Czujnik niedostępny</span><span class="trend neutral">Brak odczytu</span></div><div class="temperature-line"><span></span></div></article>
        </section>

        <section class="dashboard-grid">
          <article class="panel traffic-panel"><div class="panel-heading"><div><h3>Ruch sieciowy</h3><p>Przepustowość interfejsu WAN</p></div><button class="period-select">Ostatnia godzina <ChevronDown size={14}/></button></div><div class="traffic-legend"><span><i class="legend-purple"></i>Pobieranie <b>42,6 Mb/s</b></span><span><i class="legend-blue"></i>Wysyłanie <b>8,3 Mb/s</b></span></div><div class="chart"><div class="chart-y"><span>60</span><span>45</span><span>30</span><span>15</span><span>0</span></div><svg viewBox="0 0 640 190" preserveAspectRatio="none" aria-label="Wykres ruchu sieciowego"><defs><linearGradient id="purpleFill" x1="0" x2="0" y1="0" y2="1"><stop offset="0" stop-color="#9d5cff" stop-opacity=".36"/><stop offset="1" stop-color="#9d5cff" stop-opacity="0"/></linearGradient><linearGradient id="blueFill" x1="0" x2="0" y1="0" y2="1"><stop offset="0" stop-color="#399cff" stop-opacity=".22"/><stop offset="1" stop-color="#399cff" stop-opacity="0"/></linearGradient></defs><path class="gridline" d="M0 10H640 M0 52H640 M0 94H640 M0 136H640 M0 178H640"/><path d="M0 154 C35 150 42 100 82 110 S130 126 165 88 S220 72 250 96 S294 115 320 66 S366 20 392 58 S420 120 460 103 S500 122 540 82 S600 78 640 93 L640 180 L0 180Z" fill="url(#purpleFill)"/><path d="M0 154 C35 150 42 100 82 110 S130 126 165 88 S220 72 250 96 S294 115 320 66 S366 20 392 58 S420 120 460 103 S500 122 540 82 S600 78 640 93" fill="none" stroke="#a56aff" stroke-width="2.5"/><path d="M0 170 C35 166 48 158 82 162 S126 171 165 156 S205 166 250 154 S300 169 340 157 S385 161 420 150 S465 166 500 158 S550 151 580 160 S615 155 640 157 L640 180 L0 180Z" fill="url(#blueFill)"/><path d="M0 170 C35 166 48 158 82 162 S126 171 165 156 S205 166 250 154 S300 169 340 157 S385 161 420 150 S465 166 500 158 S550 151 580 160 S615 155 640 157" fill="none" stroke="#3b9eff" stroke-width="2"/></svg></div><div class="chart-x"><span>10:00</span><span>10:15</span><span>10:30</span><span>10:45</span><span>11:00</span><span>11:15</span></div></article>

          <article class="panel connection-panel"><div class="panel-heading"><div><h3>Stan połączeń</h3><p>Podstawowe interfejsy</p></div><span class="live-pill"><i></i> LIVE</span></div><div class="connection-list"><div class="connection-item"><span class="connection-icon"><Globe2 size={18}/></span><div><strong>Internet WAN</strong><small>10.10.248.113 · DHCP</small></div><span class="status-pill">Połączono</span></div><div class="connection-item"><span class="connection-icon"><Network size={18}/></span><div><strong>Sieć LAN</strong><small>192.168.1.1 / 24</small></div><span class="status-pill">Aktywna</span></div><div class="connection-item"><span class="connection-icon"><Wifi size={18}/></span><div><strong>Wi-Fi 2,4 GHz</strong><small>Immortal_2G</small></div><span class="status-pill">Włączone</span></div><div class="connection-item"><span class="connection-icon"><Wifi size={18}/></span><div><strong>Wi-Fi 5 GHz</strong><small>Immortal_5G</small></div><span class="status-pill">Włączone</span></div></div></article>
        </section>

        <section class="bottom-grid"><article class="panel clients-panel"><div class="panel-heading"><div><h3>Podłączone urządzenia</h3><p>Urządzenia w Twojej sieci</p></div><button class="round-arrow"><ChevronRight size={17}/></button></div><div class="client-total"><strong>7</strong><span>aktywnych klientów</span></div><div class="client-icons"><span><Smartphone size={17}/></span><span><Monitor size={17}/></span><span><Cable size={17}/></span><span><Wifi size={17}/></span><span class="more-clients">+3</span></div><button class="text-link" onclick={() => activePage = 'clients'}>Zobacz urządzenia <ChevronRight size={14}/></button></article><article class="panel quick-panel"><div class="panel-heading"><div><h3>Szybkie akcje</h3><p>Najczęściej używane funkcje</p></div></div><div class="quick-actions"><button onclick={() => activePage = 'wifi'}><Wifi size={20}/><span>Konfiguruj Wi-Fi</span></button><button onclick={() => activePage = 'clients'}><Users size={20}/><span>Urządzenia</span></button><button onclick={() => activePage = 'system'}><RefreshCw size={20}/><span>System</span></button></div></article></section>
      {:else if activePage === 'wifi'}
        <section class="welcome-row"><div><div class="eyebrow"><span class="eyebrow-line"></span> USTAWIENIA BEZPRZEWODOWE</div><h1>Wi-Fi</h1><p>Skonfiguruj sieci bezprzewodowe 2,4 GHz i 5 GHz.</p></div><div class="wifi-actions"><span class={['saved-state', saved && 'visible']}><Check size={15}/> Zapisano lokalny podgląd</span><button class="primary-btn" onclick={saveWifi}><Check size={16}/> Zapisz zmiany</button></div></section>
        <div class="wifi-tabs"><button class:selected={wifiTab === 'main'} onclick={() => wifiTab = 'main'}><Wifi size={16}/> Sieć główna</button><button class:selected={wifiTab === 'guest'} onclick={() => wifiTab = 'guest'}><Users size={16}/> Sieć gościnna</button><button class:selected={wifiTab === 'schedule'} onclick={() => wifiTab = 'schedule'}><Radio size={16}/> Harmonogram</button><button class:selected={wifiTab === 'wps'} onclick={() => wifiTab = 'wps'}><LockKeyhole size={16}/> WPS</button></div>
        {#if wifiTab === 'guest'}
          <section class="panel section-panel"><div class="band-heading"><div class="band-symbol five"><Users size={22}/></div><div><h3>Opcjonalna sieć gościnna</h3><p>Osobna sieć — wyłączona domyślnie.</p></div><label class="switch"><input type="checkbox" bind:checked={guestEnabled}/><span></span></label></div><div class="form-grid"><label>SSID<input bind:value={guestSsid}/></label><label>Pasmo<select><option>2,4 GHz</option><option>5 GHz</option><option>Oba</option></select></label><label>Zabezpieczenia<select><option>WPA2-PSK</option><option>Brak</option></select></label><label>Hasło<input type="password" placeholder="Hasło gości"/></label></div><label class="check-row" style="margin-top:16px"><input type="checkbox" bind:checked={guestIsolation}/> Izoluj gości od sieci LAN <small>Wymaga osobnego interfejsu, DHCP i strefy firewall w OpenWrt.</small></label></section>
        {:else if wifiTab === 'schedule'}
          <section class="panel section-panel"><div class="band-heading"><div class="band-symbol five"><Radio size={22}/></div><div><h3>Harmonogram radia</h3><p>Automatyczne wyłączanie i włączanie Wi-Fi.</p></div><label class="switch"><input type="checkbox"/><span></span></label></div><div class="form-grid"><label>Wyłącz o<input type="time" value="23:30"/></label><label>Włącz o<input type="time" value="07:00"/></label><label>Dni<select multiple><option>Poniedziałek</option><option>Wtorek</option><option>Środa</option><option>Czwartek</option><option>Piątek</option><option>Sobota</option><option>Niedziela</option></select></label></div><p class="muted-copy">Wymaga zadania cron po stronie routera.</p></section>
        {:else if wifiTab === 'wps'}
          <section class="panel section-panel"><div class="band-heading"><div class="band-symbol five"><LockKeyhole size={22}/></div><div><h3>Wi-Fi Protected Setup</h3><p>WPS PIN/PBC zależy od hostapd i sterownika.</p></div><label class="switch"><input type="checkbox" bind:checked={wpsEnabled}/><span></span></label></div><div class="info-note"><Shield size={17}/><div><strong>Bezpieczeństwo</strong><p>Zalecamy pozostawienie WPS wyłączonego.</p></div></div></section>
        {/if}
        <section class="wifi-cards">
          <article class="panel wifi-band"><div class="band-heading"><div class="band-symbol two"><Wifi size={22}/></div><div><h3>Sieć 2,4 GHz</h3><p>802.11 b/g/n · Większy zasięg</p></div><label class="switch"><input type="checkbox" bind:checked={band24}/><span></span></label></div><div class="form-grid"><label>Nazwa sieci (SSID)<input bind:value={ssid24}/></label><label>Widoczność sieci<select><option>Widoczna</option><option>Ukryta</option></select></label><label>Zabezpieczenia<select bind:value={security24}><option>WPA2/WPA3</option><option>WPA2-PSK</option><option>WPA3-SAE</option></select></label><label>Hasło sieci<div class="password-wrap"><input type={showPassword ? 'text' : 'password'} bind:value={password}/><button onclick={() => showPassword = !showPassword}>{#if showPassword}<EyeOff size={16}/>{:else}<Eye size={16}/>{/if}</button></div></label><label>Kanał<select bind:value={channel24}><option>Auto (1)</option><option>1</option><option>6</option><option>11</option></select></label><label>Szerokość kanału<select bind:value={width24}><option>20 MHz</option><option>40 MHz</option><option>Auto 20/40 MHz</option></select></label></div><div class="band-footer"><span><i class="online-dot"></i> Radio aktywne</span><span>Aktualny kanał: 1</span></div></article>
          <article class="panel wifi-band"><div class="band-heading"><div class="band-symbol five"><Wifi size={22}/></div><div><h3>Sieć 5 GHz</h3><p>802.11 a/n/ac · Wyższa przepustowość</p></div><label class="switch"><input type="checkbox" bind:checked={band5}/><span></span></label></div><div class="form-grid"><label>Nazwa sieci (SSID)<input bind:value={ssid5}/></label><label>Widoczność sieci<select><option>Widoczna</option><option>Ukryta</option></select></label><label>Zabezpieczenia<select bind:value={security5}><option>WPA2/WPA3</option><option>WPA2-PSK</option><option>WPA3-SAE</option></select></label><label>Hasło sieci<div class="password-wrap"><input type={showPassword ? 'text' : 'password'} bind:value={password}/><button onclick={() => showPassword = !showPassword}>{#if showPassword}<EyeOff size={16}/>{:else}<Eye size={16}/>{/if}</button></div></label><label>Kanał<select bind:value={channel5}><option>Auto (36)</option><option>36</option><option>40</option><option>44</option><option>48</option></select></label><label>Szerokość kanału<select bind:value={width5}><option>80 MHz</option><option>40 MHz</option><option>20 MHz</option></select></label></div><div class="band-footer"><span><i class="online-dot"></i> Radio aktywne</span><span>Aktualny kanał: 36 · VHT80</span></div></article>
        </section>
        <div class="info-note"><CircleHelp size={17}/><div><strong>Wskazówka dotycząca bezpieczeństwa</strong><p>WPA2/WPA3 Mixed Mode zapewnia obsługę nowszych urządzeń oraz kompatybilność ze starszymi klientami. Dostępne opcje będą zależeć od sterownika i możliwości urządzenia.</p></div></div>
      {:else if activePage === 'network'}
        <section class="welcome-row"><div><div class="eyebrow">WAN · LAN · VLAN</div><h1>Sieć</h1><p>Połączenie WAN, mostek LAN i uproszczona konfiguracja VLAN.</p></div><button class="primary-btn" onclick={() => localNotice = 'Zmiany przygotowane lokalnie — nie zapisano ich na routerze.'}><Check size={15}/> Zapisz zmiany</button></section>
        <section class="panel section-panel"><div class="panel-heading"><div><h3>Internet WAN</h3><p>wan · modem ZTE MC889</p></div><span class="status-pill">DHCP</span></div><div class="form-grid"><label>Protokół<select bind:value={wanProtocol}><option value="dhcp">DHCP</option><option value="static">Statyczny adres IP</option></select></label><label>MTU<input value="1500" readonly/></label><label>Adres IP<input bind:value={wanIp} disabled={wanProtocol !== 'static'}/></label><label>Maska<input bind:value={wanMask} disabled={wanProtocol !== 'static'}/></label><label>Brama domyślna<input bind:value={wanGateway} disabled={wanProtocol !== 'static'}/></label><label>DNS<select bind:value={wanDns}><option value="auto">Automatycznie (DHCP)</option><option value="1.1.1.1">1.1.1.1</option><option value="8.8.8.8">8.8.8.8</option></select></label></div><p class="muted-copy" style="margin-top:12px">DHCP pobiera adres, maskę i bramę automatycznie — pola są zablokowane. PPPoE usunięte, ponieważ nie jest używane.</p></section>
        <section class="panel section-panel"><div class="panel-heading"><div><h3>LAN · mostek</h3><p>Mostek łączy porty LAN i Wi-Fi.</p></div><span class="status-pill">Aktywny</span></div><div class="form-grid"><label>Adres routera<input value="192.168.1.1"/></label><label>Maska<select><option>255.255.255.0 (/24)</option><option>255.255.0.0 (/16)</option></select></label><label>DHCP od<input value="192.168.1.100"/></label><label>DHCP do<input value="192.168.1.249"/></label><label>Dzierżawa<select><option>12h</option><option>24h</option><option>7d</option></select></label><label>Nazwa mostka<input value="br-lan" readonly/></label></div><div class="info-note"><CircleHelp size={17}/><div><strong>br-lan a vlan1</strong><p>Nie zmieniamy nazwy br-lan na vlan1: br-lan jest mostkiem, a VLAN 1 to osobny identyfikator sieci. Zrobimy kreator VLAN, ale nazwa mostka pozostanie poprawna.</p></div></div></section>
        <section class="panel section-panel"><div class="panel-heading"><div><h3>VLAN</h3><p>Prosty widok do tworzenia VLAN-ów. Port mapping wymaga odczytu switcha swconfig.</p></div><button class="secondary-btn" onclick={() => localNotice = 'Nowy VLAN dodasz po odczytaniu mapowania portów switcha.'}>+ Dodaj VLAN</button></div><div class="data-table"><div class="table-row table-head"><span>VID</span><span>Nazwa</span><span>Typ</span><span>Przypisanie</span></div><div class="table-row"><strong>1</strong><span>LAN</span><span>Untagged</span><span>br-lan</span></div></div><div class="info-note"><CircleHelp size={17}/><div><strong>Archer C2 v3</strong><p>Urządzenie korzysta z switcha ath79/swconfig. Nie wpisujemy na sztywno portów, dopóki nie odczytamy rzeczywistej mapy CPU/uplink i LAN.</p></div></div></section>
        <section class="welcome-row"><div><div class="eyebrow">KONFIGURACJA INTERFEJSÓW</div><h1>Sieć</h1><p>Połączenie WAN, adresacja LAN i DNS.</p></div><button class="primary-btn" onclick={() => localNotice = 'Ustawienia zapisane w podglądzie.'}><Check size={15}/> Zapisz zmiany</button></section>
        <section class="dashboard-grid"><article class="panel"><div class="panel-heading"><div><h3>Internet WAN</h3><p>eth0 · Połączenie z modemem</p></div><span class="status-pill">Połączono</span></div><div class="form-grid"><label>Protokół<select><option>DHCP</option><option>Statyczny</option><option>PPPoE</option></select></label><label>MTU<input value="1500" readonly/></label><label>Adres IPv4<input value="10.10.248.113/30" readonly/></label><label>Brama<input value="10.10.248.114" readonly/></label><label>DNS<select><option>Automatyczne</option><option>1.1.1.1</option><option>8.8.8.8</option></select></label><label>Interfejs<input value="wan" readonly/></label></div></article><article class="panel"><div class="panel-heading"><div><h3>Sieć LAN</h3><p>Mostek br-lan</p></div><span class="status-pill">Aktywna</span></div><div class="form-grid"><label>Adres routera<input value="192.168.1.1"/></label><label>Maska<select><option>255.255.255.0 (/24)</option><option>255.255.0.0 (/16)</option></select></label><label>Początek DHCP<input value="192.168.1.100"/></label><label>Koniec DHCP<input value="192.168.1.249"/></label><label>Dzierżawa<select><option>12 godzin</option><option>24 godziny</option><option>7 dni</option></select></label><label>Mostek<input value="br-lan" readonly/></label></div></article></section>
        <section class="panel section-panel"><div class="panel-heading"><div><h3>Interfejsy</h3><p>Podgląd stanu urządzeń sieciowych</p></div></div><div class="data-table"><div class="table-row table-head"><span>Interfejs</span><span>Typ</span><span>Adres</span><span>Status</span></div><div class="table-row"><strong>wan</strong><span>Ethernet · DHCP</span><span>10.10.248.113</span><span class="status-pill">UP</span></div><div class="table-row"><strong>br-lan</strong><span>Bridge</span><span>192.168.1.1</span><span class="status-pill">UP</span></div><div class="table-row"><strong>phy0-ap0</strong><span>Wi-Fi 2,4 GHz</span><span>—</span><span class="status-pill">UP</span></div><div class="table-row"><strong>phy1-ap0</strong><span>Wi-Fi 5 GHz</span><span>—</span><span class="status-pill">UP</span></div></div></section>
      {:else if activePage === 'clients'}
        <section class="welcome-row"><div><div class="eyebrow">URZĄDZENIA W SIECI</div><h1>Klienci</h1><p>Lista urządzeń korzystających z sieci lokalnej.</p></div><button class="secondary-btn" onclick={() => localNotice = 'Lista odświeżona — dane demonstracyjne.'}><RefreshCw size={15}/> Odśwież</button></section>
        <section class="metric-grid"><article class="metric-card"><div class="metric-head"><span>Urządzenia</span><span class="metric-icon purple"><Users size={17}/></span></div><div class="metric-value">7</div><div class="metric-foot">Wykryte w sieci</div></article><article class="metric-card"><div class="metric-head"><span>Wi-Fi</span><span class="metric-icon blue"><Wifi size={17}/></span></div><div class="metric-value">5</div><div class="metric-foot">Klienci bezprzewodowi</div></article><article class="metric-card"><div class="metric-head"><span>Ethernet</span><span class="metric-icon green"><Cable size={17}/></span></div><div class="metric-value">2</div><div class="metric-foot">Połączenia kablowe</div></article><article class="metric-card"><div class="metric-head"><span>Nowe</span><span class="metric-icon orange"><Bell size={17}/></span></div><div class="metric-value">1</div><div class="metric-foot">Ostatnie 24 godziny</div></article></section>
        <section class="panel section-panel"><div class="panel-heading"><div><h3>Podłączone urządzenia</h3><p>Przykładowe dane — integracja DHCP i hostapd będzie później.</p></div><span class="live-pill">7 URZĄDZEŃ</span></div><div class="data-table"><div class="table-row table-head clients-table"><span>Urządzenie</span><span>Adres IP</span><span>MAC</span><span>Połączenie</span><span>Status</span></div>{#each [{name:'Laptop',ip:'192.168.1.101',mac:'A4:5E:60:12:34:01',type:'Wi-Fi 5 GHz'},{name:'Telefon',ip:'192.168.1.102',mac:'8C:7A:15:12:34:02',type:'Wi-Fi 5 GHz'},{name:'Smart TV',ip:'192.168.1.103',mac:'10:2B:41:12:34:03',type:'Ethernet'},{name:'Tablet',ip:'192.168.1.104',mac:'B0:4A:39:12:34:04',type:'Wi-Fi 2,4 GHz'},{name:'Konsola',ip:'192.168.1.105',mac:'54:8C:A0:12:34:05',type:'Ethernet'},{name:'Telefon 2',ip:'192.168.1.106',mac:'C2:11:9A:12:34:06',type:'Wi-Fi 2,4 GHz'},{name:'IoT',ip:'192.168.1.107',mac:'D0:37:45:12:34:07',type:'Wi-Fi 2,4 GHz'}] as client}<div class="table-row clients-table"><strong>{client.name}</strong><span>{client.ip}</span><span>{client.mac}</span><span>{client.type}</span><span class="status-pill">Online</span></div>{/each}</div></section>
      {:else if activePage === 'qos'}
        <section class="welcome-row"><div><div class="eyebrow">PRIORYTETY I PRZEPUSTOWOŚĆ</div><h1>QoS</h1><p>Kontrola przepustowości i priorytetów ruchu.</p></div><button class="primary-btn" onclick={() => localNotice = 'Konfiguracja QoS zapisana w podglądzie.'}><Check size={15}/> Zapisz</button></section>
        <section class="panel section-panel"><div class="band-heading"><div class="band-symbol five"><Gauge size={22}/></div><div><h3>Smart Queue Management</h3><p>Ogranicz opóźnienia przy dużym obciążeniu łącza.</p></div><label class="switch"><input type="checkbox" bind:checked={qosEnabled}/><span></span></label></div><div class="form-grid"><label>Pobieranie (Mb/s)<input type="number" value="100" min="1"/></label><label>Wysyłanie (Mb/s)<input type="number" value="20" min="1"/></label><label>Interfejs<select><option>wan</option><option>br-lan</option></select></label><label>Algorytm<select><option>CAKE</option><option>fq_codel</option></select></label></div><div class="info-note"><CircleHelp size={17}/><div><strong>Uwaga dla Archer C2 v3</strong><p>QCA9563 ma ograniczoną wydajność. CAKE może mocno obciążać CPU — limity i algorytm trzeba sprawdzić pomiarami przed aktywacją.</p></div></div></section>
        <section class="dashboard-grid"><article class="panel"><div class="panel-heading"><div><h3>Priorytety ruchu</h3><p>Przykładowy profil kolejkowania</p></div></div><div class="priority-list"><div><strong>Wysoki · Głos i wideokonferencje</strong><small>VoIP, WebRTC</small></div><div><strong>Średni · Gry online</strong><small>Niski ping</small></div><div><strong>Normalny · Przeglądanie WWW</strong><small>Ruch standardowy</small></div><div><strong>Niski · Pobieranie w tle</strong><small>Ruch w tle</small></div></div></article><article class="panel"><div class="panel-heading"><div><h3>Stan kolejkowania</h3><p>Podgląd koncepcyjny</p></div></div><div class="qos-summary"><strong>{qosEnabled ? 'Włączone' : 'Wyłączone'}</strong><span>Statystyki pojawią się po integracji.</span><span class="muted-copy">Dane nie pochodzą z routera.</span></div></article></section>
      {:else if activePage === 'firewall'}
        <section class="welcome-row"><div><div class="eyebrow">OCHRONA SIECI</div><h1>Firewall</h1><p>Zapora, filtrowanie i dostęp do usług routera.</p></div><button class="primary-btn" onclick={() => localNotice = 'Reguły zapory zapisane lokalnie.'}><Check size={15}/> Zapisz reguły</button></section>
        <section class="panel section-panel"><div class="band-heading"><div class="band-symbol five"><Shield size={22}/></div><div><h3>Zapora sieciowa</h3><p>Ochrona ruchu przychodzącego i przekazywanego.</p></div><label class="switch"><input type="checkbox" bind:checked={firewallEnabled}/><span></span></label></div><div class="firewall-options"><label class="check-row"><input type="checkbox" checked/> Ochrona przed SYN flood <small>Ograniczanie wybranych prób przeciążenia TCP.</small></label><label class="check-row"><input type="checkbox"/> Odpowiadaj na ping z WAN <small>Umożliwia wykrywanie routera z Internetu.</small></label></div></section>
        <section class="dashboard-grid"><article class="panel"><div class="panel-heading"><div><h3>Strefy zapory</h3><p>Domyślna polityka ruchu</p></div></div><div class="zone-list"><div><strong>LAN</strong><span>Wejście: ACCEPT</span><span>Wyjście: ACCEPT</span><span class="status-pill">Zaufana</span></div><div><strong>WAN</strong><span>Wejście: REJECT</span><span>Wyjście: ACCEPT</span><span class="status-pill">Zewnętrzna</span></div></div></article><article class="panel"><div class="panel-heading"><div><h3>Przekierowanie portów</h3><p>Reguły DNAT — podgląd</p></div><button class="secondary-btn" onclick={() => localNotice = 'Dodawanie reguł będzie dostępne po integracji backendu.'}>+ Dodaj regułę</button></div><div class="empty-inline"><Shield size={22}/><strong>Brak skonfigurowanych reguł</strong><span>Dane demonstracyjne.</span></div></article></section>
      {:else if activePage === 'services'}
        <section class="welcome-row"><div><div class="eyebrow">USŁUGI SYSTEMOWE</div><h1>Usługi</h1><p>Usługi działające na routerze.</p></div><button class="secondary-btn" onclick={() => localNotice = 'Lista usług odświeżona (dane demonstracyjne).'}><RefreshCw size={15}/> Odśwież</button></section>
        <section class="panel section-panel"><div class="panel-heading"><div><h3>Usługi sieciowe</h3><p>Przełączniki są demonstracyjne — nie zmieniają stanu routera.</p></div></div><div class="service-list"><div class="service-row"><span class="service-icon"><Network size={18}/></span><div><strong>dnsmasq</strong><small>DHCP i DNS · port 53 / 67</small></div><span class="status-pill">Aktywna</span><label class="switch"><input type="checkbox" bind:checked={dhcpEnabled}/><span></span></label></div><div class="service-row"><span class="service-icon"><Globe2 size={18}/></span><div><strong>DNS forwarder</strong><small>Przekazywanie zapytań DNS</small></div><span class="status-pill">Aktywna</span><label class="switch"><input type="checkbox" bind:checked={dnsEnabled}/><span></span></label></div><div class="service-row"><span class="service-icon"><Activity size={18}/></span><div><strong>NTP client</strong><small>Synchronizacja czasu systemowego</small></div><span class="status-pill">Aktywna</span><label class="switch"><input type="checkbox" bind:checked={ntpEnabled}/><span></span></label></div><div class="service-row"><span class="service-icon"><Cable size={18}/></span><div><strong>UPnP / miniupnpd</strong><small>Automatyczne mapowanie portów</small></div><span class="status-pill">Wyłączona</span><label class="switch"><input type="checkbox" bind:checked={upnpEnabled}/><span></span></label></div></div></section>
      {:else if activePage === 'system'}
        <section class="welcome-row"><div><div class="eyebrow">INFORMACJE I KONSERWACJA</div><h1>System</h1><p>Informacje o urządzeniu, oprogramowaniu i zasobach.</p></div></section>
        <section class="hero-card system-hero"><div class="hero-copy"><div class="hero-tag"><span></span> INFORMACJE O URZĄDZENIU</div><h2>ImmortalWrt<br/><em>25.12 SNAPSHOT</em></h2><p>TP-Link Archer C2 v3 · ath79/generic · QCA9563</p><div class="hero-meta"><span><Check size={14}/> System uruchomiony</span><span><Activity size={14}/> Kernel 6.12</span></div></div><div class="router-art"><div class="router-halo"></div><Router size={100} strokeWidth={0.8}/></div></section>
        <section class="metric-grid"><article class="metric-card"><div class="metric-head"><span>Procesor</span><span class="metric-icon purple"><Cpu size={17}/></span></div><div class="metric-value">QCA9563</div><div class="metric-foot">1 rdzeń · 775 MHz</div></article><article class="metric-card"><div class="metric-head"><span>Pamięć RAM</span><span class="metric-icon blue"><Activity size={17}/></span></div><div class="metric-value">64<small>MB</small></div><div class="metric-foot">Około 57 MB dostępne</div></article><article class="metric-card"><div class="metric-head"><span>Pamięć flash</span><span class="metric-icon green"><HardDrive size={17}/></span></div><div class="metric-value">8<small>MB</small></div><div class="metric-foot">Ograniczona przestrzeń overlay</div></article><article class="metric-card"><div class="metric-head"><span>Architektura</span><span class="metric-icon orange"><Router size={17}/></span></div><div class="metric-value">MIPS</div><div class="metric-foot">Qualcomm Atheros</div></article></section>
        <section class="dashboard-grid"><article class="panel"><div class="panel-heading"><div><h3>Oprogramowanie</h3><p>Wersja systemu</p></div></div><div class="system-info"><div><span>Dystrybucja</span><strong>ImmortalWrt</strong></div><div><span>Wersja</span><strong>25.12-SNAPSHOT</strong></div><div><span>Platforma</span><strong>ath79/generic</strong></div><div><span>Jądro Linux</span><strong>6.12.122</strong></div><div><span>Model</span><strong>TP-Link Archer C2 v3</strong></div></div></article><article class="panel"><div class="panel-heading"><div><h3>Konserwacja</h3><p>Operacje administracyjne</p></div></div><div class="maintenance-actions"><button class="secondary-btn" onclick={() => localNotice = 'Restart usługi wymaga połączenia z API.'}><RefreshCw size={15}/> Restart usług</button><button class="secondary-btn" onclick={() => localNotice = 'Sprawdzanie aktualizacji wymaga połączenia z routerem.'}><Activity size={15}/> Sprawdź aktualizacje</button><button class="secondary-btn" onclick={() => localNotice = 'Restart routera jest zablokowany w trybie demonstracyjnym.'}>Uruchom ponownie router</button></div></article></section>
      {/if}
      {#if localNotice}<div class="info-note"><Check size={17}/><div><strong>{localNotice}</strong><p>Interakcja demonstracyjna. Panel nie jest jeszcze połączony z API routera.</p></div></div>{/if}
      <footer><span>ImmortalWrt Control Center <b>·</b> build 0.1.0</span><span>Stworzone dla Archer C2 v3 <span class="footer-heart">✦</span></span></footer>
    </div>
  </main>
</div>
