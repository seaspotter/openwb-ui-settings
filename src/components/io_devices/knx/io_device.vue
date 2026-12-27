<template>
  <div class="io-device-knx">
    <openwb-base-alert subtype="info">
      Die Ein- und Ausgänge werden über ein KNX/IP-Gateway (Tunneling) angebunden. Jeder Eingang liest den Zustand einer
      Gruppenadresse (Status). Jeder Ausgang schaltet eine Gruppenadresse ein oder aus und liest den tatsächlichen
      Zustand über eine zweite Gruppenadresse (Status) zurück. Es werden nur Schaltbefehle (ein/aus) unterstützt.
    </openwb-base-alert>
    <openwb-base-text-input
      title="IP oder Hostname des Gateways"
      subtype="host"
      required
      :model-value="ioDevice.configuration.host"
      @update:model-value="updateConfiguration($event, 'configuration.host')"
    />
    <openwb-base-number-input
      title="Port"
      required
      :min="1"
      :max="65535"
      :model-value="ioDevice.configuration.port"
      @update:model-value="updateConfiguration($event, 'configuration.port')"
    />

    <openwb-base-heading>Eingänge</openwb-base-heading>
    <div
      v-for="(entry, index) in inputs"
      :key="`input-${index}`"
      class="border rounded p-2 mb-2"
    >
      <openwb-base-text-input
        title="Name"
        required
        :pattern="namePattern"
        :model-value="entry.name"
        @update:model-value="updateEntry('inputs', index, 'name', $event)"
      >
        <template #help>
          Buchstaben, Ziffern, "_" und "-". Der Name wird in den Aktionen als Eingang angeboten.
        </template>
      </openwb-base-text-input>
      <openwb-base-text-input
        title="Gruppenadresse Status"
        required
        :pattern="addressPattern"
        :model-value="entry.status_ga"
        @update:model-value="updateEntry('inputs', index, 'status_ga', $event)"
      >
        <template #help> Beispiel: 1/2/3 </template>
      </openwb-base-text-input>
      <openwb-base-click-button
        class="btn-danger"
        @button-clicked="removeEntry('inputs', index)"
      >
        <font-awesome-icon :icon="['fas', 'trash']" />
        Eingang entfernen
      </openwb-base-click-button>
    </div>
    <openwb-base-click-button
      class="btn-success mb-3"
      @button-clicked="addEntry('inputs', { name: '', status_ga: '' })"
    >
      <font-awesome-icon :icon="['fas', 'plus']" />
      Eingang hinzufügen
    </openwb-base-click-button>

    <openwb-base-heading>Ausgänge</openwb-base-heading>
    <div
      v-for="(entry, index) in outputs"
      :key="`output-${index}`"
      class="border rounded p-2 mb-2"
    >
      <openwb-base-text-input
        title="Name"
        required
        :pattern="namePattern"
        :model-value="entry.name"
        @update:model-value="updateEntry('outputs', index, 'name', $event)"
      >
        <template #help>
          Buchstaben, Ziffern, "_" und "-". Der Name wird in den Aktionen als Ausgang angeboten.
        </template>
      </openwb-base-text-input>
      <openwb-base-text-input
        title="Gruppenadresse Schalten"
        required
        :pattern="addressPattern"
        :model-value="entry.write_ga"
        @update:model-value="updateEntry('outputs', index, 'write_ga', $event)"
      >
        <template #help> Beispiel: 2/1/1 </template>
      </openwb-base-text-input>
      <openwb-base-text-input
        title="Gruppenadresse Status"
        required
        :pattern="addressPattern"
        :model-value="entry.status_ga"
        @update:model-value="updateEntry('outputs', index, 'status_ga', $event)"
      >
        <template #help> Beispiel: 2/1/2 </template>
      </openwb-base-text-input>
      <openwb-base-click-button
        class="btn-danger"
        @button-clicked="removeEntry('outputs', index)"
      >
        <font-awesome-icon :icon="['fas', 'trash']" />
        Ausgang entfernen
      </openwb-base-click-button>
    </div>
    <openwb-base-click-button
      class="btn-success mb-3"
      @button-clicked="addEntry('outputs', { name: '', write_ga: '', status_ga: '' })"
    >
      <font-awesome-icon :icon="['fas', 'plus']" />
      Ausgang hinzufügen
    </openwb-base-click-button>
  </div>
</template>

<script>
import OpenwbIoDeviceConfigMixin from "../OpenwbIoDeviceConfigMixin.vue";

export default {
  name: "IoDeviceKnx",
  mixins: [OpenwbIoDeviceConfigMixin],
  data() {
    return {
      namePattern: "[A-Za-z0-9_\\-]+",
      addressPattern: "[0-9]{1,2}/[0-9]{1,2}/[0-9]{1,3}",
    };
  },
  computed: {
    inputs() {
      return this.ioDevice.configuration.inputs ?? [];
    },
    outputs() {
      return this.ioDevice.configuration.outputs ?? [];
    },
  },
  methods: {
    updateEntries(kind, entries) {
      this.updateConfiguration(entries, `configuration.${kind}`);
      // Die Ein- und Ausgänge ergeben sich aus den Namen der Einträge
      const pins = Object.fromEntries(entries.filter((entry) => entry.name).map((entry) => [entry.name, false]));
      this.updateConfiguration(pins, `${kind === "inputs" ? "input" : "output"}.digital`);
    },
    updateEntry(kind, index, field, value) {
      this.updateEntries(
        kind,
        this[kind].map((entry, entryIndex) => (entryIndex === index ? { ...entry, [field]: value } : entry)),
      );
    },
    addEntry(kind, entry) {
      this.updateEntries(kind, [...this[kind], entry]);
    },
    removeEntry(kind, index) {
      this.updateEntries(
        kind,
        this[kind].filter((_, entryIndex) => entryIndex !== index),
      );
    },
  },
};
</script>
