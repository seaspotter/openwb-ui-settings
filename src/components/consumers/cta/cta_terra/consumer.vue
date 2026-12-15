<template>
  <div class="consumer-cta-terra">
    <openwb-base-heading> Einstellungen für CTA Optiheat Terra (Modbus TCP) </openwb-base-heading>
    <openwb-base-text-input
      title="IP oder Hostname"
      subtype="host"
      required
      :model-value="consumer.configuration.ip_address"
      @update:model-value="updateConfiguration($event, 'configuration.ip_address')"
    />
    <openwb-base-number-input
      title="Port"
      required
      :min="1"
      :max="65535"
      :model-value="consumer.configuration.port"
      @update:model-value="updateConfiguration($event, 'configuration.port')"
    />
    <openwb-base-number-input
      title="Modbus ID"
      required
      :min="1"
      :max="255"
      :model-value="consumer.configuration.modbus_id"
      @update:model-value="updateConfiguration($event, 'configuration.modbus_id')"
    />
    <openwb-base-alert subtype="info">
      <p>
        Ist der Verbraucher ausgeschaltet, sendet openWB den SG-Ready-Zustand 1 (Gesperrt) an die Wärmepumpe. Dabei ist
        die gesamte Anlage gesperrt. Beim Einschalten wird der hier gewählte Zustand gesendet.
      </p>
      <p>"Wunsch" und "Zwang" lösen eine Warmwasserladung auf den Legionellensollwert aus (maximal 5-mal täglich).</p>
    </openwb-base-alert>
    <openwb-base-select-input
      title="SG-Ready-Zustand, wenn eingeschaltet"
      not-selected="Bitte auswählen"
      required
      :options="[
        { value: 2, text: '2 - Automatik (Normalbetrieb)' },
        { value: 3, text: '3 - Wunsch (Betrieb leicht erhöht)' },
        { value: 4, text: '4 - Zwang (Betrieb aktiv)' },
      ]"
      :model-value="consumer.configuration.switch_on_state"
      @update:model-value="updateConfiguration($event, 'configuration.switch_on_state')"
    />
  </div>
</template>

<script>
import ConsumerConfigMixin from "../../ConsumerConfigMixin.vue";

export default {
  name: "ConsumerCtaTerra",
  mixins: [ConsumerConfigMixin],
};
</script>
