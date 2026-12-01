<script lang="ts">
  import {
    customOverpassServers,
    defaultServer,
    overpassServer,
    overpassServers,
  } from "./index.js";

  let newServer = $state("");

  // fetchOverpass appends "interpreter", so normalize to the base API URL
  function normalize(url: string): string {
    url = url.trim().replace(/interpreter\/?$/, "");
    return url.endsWith("/") ? url : url + "/";
  }

  function addServer(e: SubmitEvent) {
    e.preventDefault();
    if (!newServer.trim()) {
      return;
    }
    let url = normalize(newServer);
    if (
      !overpassServers.includes(url) &&
      !$customOverpassServers.includes(url)
    ) {
      $customOverpassServers = [...$customOverpassServers, url];
    }
    $overpassServer = url;
    newServer = "";
  }

  function removeServer(url: string) {
    $customOverpassServers = $customOverpassServers.filter((x) => x != url);
    if ($overpassServer == url) {
      $overpassServer = defaultServer;
    }
  }
</script>

<details class="mt-3">
  <summary>Change Overpass server</summary>
  <div class="mt-2">
    {#each overpassServers as server}
      <div class="form-check">
        <input
          class="form-check-input"
          type="radio"
          name="overpass-server"
          id="server-{server}"
          value={server}
          bind:group={$overpassServer}
        />
        <label class="form-check-label" for="server-{server}">
          {server}
        </label>
      </div>
    {/each}

    {#each $customOverpassServers as server}
      <div class="form-check d-flex align-items-center gap-2">
        <input
          class="form-check-input"
          type="radio"
          name="overpass-server"
          id="server-{server}"
          value={server}
          bind:group={$overpassServer}
        />
        <label class="form-check-label" for="server-{server}">
          {server}
        </label>
        <button
          type="button"
          class="btn btn-sm btn-outline-danger py-0"
          title="Remove this server"
          onclick={() => removeServer(server)}
        >
          X
        </button>
      </div>
    {/each}

    <form class="input-group input-group-sm mt-2" onsubmit={addServer}>
      <input
        type="url"
        class="form-control"
        placeholder="https://api.fairwaymapper.com/k/YOUR_KEY/api/"
        bind:value={newServer}
      />
      <button type="submit" class="btn btn-outline-secondary">
        Add server
      </button>
    </form>
  </div>
</details>
