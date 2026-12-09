<template>
  <div>
    <b-card>
      <template v-slot:header>SSVC Project Context</template>
      <b-alert v-if="error" variant="danger" show>{{ error }}</b-alert>
      <b-form-group label="Status">
        <b-form-input :value="status || '-'" readonly />
      </b-form-group>
      <b-form-group
        label="System Exposure"
        description="How exposed this system is to attackers."
      >
        <b-form-select
          v-model="systemExposure"
          :options="systemExposureOptions"
          :disabled="!canEdit"
        />
      </b-form-group>
      <b-form-group
        label="Safety Impact"
        description="Worst credible impact on human safety."
      >
        <b-form-select
          v-model="safetyImpact"
          :options="safetyImpactOptions"
          :disabled="!canEdit"
        />
      </b-form-group>
      <b-form-group
        label="Mission Impact"
        description="Impact on the mission if this system is compromised."
      >
        <b-form-select
          v-model="missionImpact"
          :options="missionImpactOptions"
          :disabled="!canEdit"
        />
      </b-form-group>
      <b-form-group label="Human Impact">
        <b-form-input :value="humanImpact || '-'" readonly />
      </b-form-group>
      <b-button variant="primary" :disabled="!canEdit || saving" @click="save">
        {{ $t('message.save') }}
      </b-button>
      <b-button
        variant="secondary"
        class="ms-2"
        :disabled="saving"
        @click="load"
      >
        {{ $t('message.cancel') }}
      </b-button>
    </b-card>
  </div>
</template>

<script setup>
import { computed, getCurrentInstance, onMounted, ref } from 'vue';
import {
  hasPermission,
  PORTFOLIO_MANAGEMENT,
  PORTFOLIO_MANAGEMENT_UPDATE,
} from '../../../shared/permissions';

const props = defineProps({ uuid: String });
const { proxy } = getCurrentInstance();
const unset = { value: null, text: '-' };
const status = ref(null);
const systemExposure = ref(null);
const safetyImpact = ref(null);
const missionImpact = ref(null);
const humanImpact = ref(null);
const error = ref(null);
const saving = ref(false);
const systemExposureOptions = [
  unset,
  { value: 'SMALL', text: 'Small' },
  { value: 'CONTROLLED', text: 'Controlled' },
  { value: 'OPEN', text: 'Open' },
];
const safetyImpactOptions = [
  unset,
  { value: 'NEGLIGIBLE', text: 'Negligible' },
  { value: 'MARGINAL', text: 'Marginal' },
  { value: 'CRITICAL', text: 'Critical' },
  { value: 'CATASTROPHIC', text: 'Catastrophic' },
];
const missionImpactOptions = [
  unset,
  { value: 'DEGRADED', text: 'Degraded' },
  { value: 'MEF_SUPPORT_CRIPPLED', text: 'MEF Support Crippled' },
  { value: 'MEF_FAILURE', text: 'MEF Failure' },
  { value: 'MISSION_FAILURE', text: 'Mission Failure' },
];
const canEdit = computed(
  () =>
    hasPermission(PORTFOLIO_MANAGEMENT) ||
    hasPermission(PORTFOLIO_MANAGEMENT_UPDATE),
);
const contextUrl = computed(
  () => `${proxy.$api.BASE_URL}/api/v2/projects/${props.uuid}/ssvc-context`,
);

async function load() {
  error.value = null;
  try {
    const response = await proxy.axios.get(contextUrl.value);
    status.value = response.data.status || null;
    systemExposure.value = response.data.system_exposure || null;
    safetyImpact.value = response.data.safety_impact || null;
    missionImpact.value = response.data.mission_impact || null;
    humanImpact.value = response.data.human_impact || null;
  } catch {
    error.value = 'Failed to load SSVC context.';
  }
}

async function save() {
  error.value = null;
  saving.value = true;
  try {
    await proxy.axios.put(contextUrl.value, {
      system_exposure: systemExposure.value,
      safety_impact: safetyImpact.value,
      mission_impact: missionImpact.value,
    });
    await load();
  } catch {
    error.value = 'Failed to save SSVC context.';
  } finally {
    saving.value = false;
  }
}

onMounted(load);
</script>
