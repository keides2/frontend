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
    <b-card class="mt-3">
      <template v-slot:header
        >SSVC Evaluations ({{ rangeStart }}-{{ rangeEnd }} /
        {{ total }})</template
      >
      <b-alert v-if="listError" variant="danger" show>{{ listError }}</b-alert>
      <b-row>
        <b-col md="4">
          <b-form-group label="Decision">
            <b-form-select
              v-model="decisionFilter"
              :options="decisionOptions"
              @change="resetAndLoad"
            />
          </b-form-group>
        </b-col>
        <b-col md="4">
          <b-form-group label="Evaluation Status">
            <b-form-select
              v-model="statusFilter"
              :options="statusOptions"
              @change="resetAndLoad"
            />
          </b-form-group>
        </b-col>
      </b-row>
      <b-table
        :items="evaluations"
        :fields="fields"
        striped
        hover
        @row-clicked="showDetail"
      >
        <template #cell(decision)="row">{{
          row.item.decision || 'Not Evaluated'
        }}</template>
      </b-table>
      <b-button
        v-if="pageTokenStack.length"
        variant="secondary"
        class="me-2"
        @click="previousPage"
      >
        Previous
      </b-button>
      <b-button v-if="nextPageToken" variant="secondary" @click="nextPage"
        >Next</b-button
      >
    </b-card>
    <b-modal v-model="showDetailModal" title="SSVC Detail" ok-only>
      <div v-if="detail">
        <p><strong>Vulnerability:</strong> {{ detail.vulnerability_id }}</p>
        <p>
          <strong>Decision:</strong> {{ detail.decision || 'Not Evaluated' }}
        </p>
        <p>
          <strong>Evaluation Status:</strong> {{ detail.evaluation_status }}
        </p>
        <p><strong>System Exposure:</strong> {{ systemExposure || '-' }}</p>
        <p><strong>Safety Impact:</strong> {{ safetyImpact || '-' }}</p>
        <p><strong>Mission Impact:</strong> {{ missionImpact || '-' }}</p>
        <p><strong>Human Impact:</strong> {{ detail.human_impact || '-' }}</p>
        <p v-if="detail.missing_inputs?.length">
          <strong>Missing:</strong> {{ detail.missing_inputs.join(', ') }}
        </p>
        <p v-if="detail.unresolved_inputs?.length">
          <strong>Unresolved:</strong> {{ detail.unresolved_inputs.join(', ') }}
        </p>
        <p v-if="detail.invalid_inputs?.length">
          <strong>Invalid:</strong> {{ detail.invalid_inputs.join(', ') }}
        </p>
      </div>
    </b-modal>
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
const evaluations = ref([]);
const total = ref(0);
const nextPageToken = ref(null);
const pageTokenStack = ref([]);
const rangeStart = computed(() =>
  evaluations.value.length ? pageTokenStack.value.length * 20 + 1 : 0,
);
const rangeEnd = computed(() =>
  evaluations.value.length
    ? rangeStart.value + evaluations.value.length - 1
    : 0,
);
const listError = ref(null);
const detail = ref(null);
const showDetailModal = ref(false);
const decisionFilter = ref(null);
const statusFilter = ref(null);
const decisionOptions = [
  { value: null, text: 'All' },
  { value: 'IMMEDIATE', text: 'Immediate' },
  { value: 'OUT_OF_CYCLE', text: 'Out-of-Cycle' },
  { value: 'SCHEDULED', text: 'Scheduled' },
  { value: 'DEFER', text: 'Defer' },
];
const statusOptions = [
  { value: null, text: 'All' },
  { value: 'EVALUATED', text: 'Evaluated' },
  { value: 'NOT_EVALUATED', text: 'Not Evaluated' },
];
const fields = [
  { key: 'vulnerability_id', label: 'Vulnerability' },
  { key: 'source', label: 'Source' },
  { key: 'evaluation_status', label: 'Status' },
  { key: 'decision', label: 'Decision' },
  { key: 'human_impact', label: 'Human Impact' },
];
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
    proxy.$toastr.s('SSVC context saved');
  } catch {
    error.value = 'Failed to save SSVC context.';
  } finally {
    saving.value = false;
  }
}

function resetAndLoad() {
  pageTokenStack.value = [];
  loadEvaluations();
}

function nextPage() {
  pageTokenStack.value.push(nextPageToken.value);
  loadEvaluations(nextPageToken.value);
}

function previousPage() {
  pageTokenStack.value.pop();
  loadEvaluations(
    pageTokenStack.value[pageTokenStack.value.length - 1] || null,
  );
}

async function showDetail(row) {
  const item = row.item || row;
  try {
    const response = await proxy.axios.get(
      `${proxy.$api.BASE_URL}/api/v2/projects/${props.uuid}/ssvc-evaluations/${item.component_uuid}/${item.vulnerability_uuid}`,
    );
    detail.value = { ...item, ...response.data };
    showDetailModal.value = true;
  } catch {
    listError.value = 'Failed to load SSVC detail.';
  }
}

async function loadEvaluations(pageToken = null) {
  listError.value = null;
  try {
    const response = await proxy.axios.get(
      `${proxy.$api.BASE_URL}/api/v2/projects/${props.uuid}/ssvc-evaluations`,
      {
        params: {
          sort_by: 'decision',
          sort_direction: 'DESC',
          limit: 20,
          decision: decisionFilter.value || undefined,
          evaluation_status: statusFilter.value || undefined,
          page_token: pageToken || undefined,
        },
      },
    );
    evaluations.value = response.data.items || [];
    total.value = response.data.total?.count ?? evaluations.value.length;
    nextPageToken.value = response.data.next_page_token || null;
  } catch {
    listError.value = 'Failed to load SSVC evaluations.';
  }
}

onMounted(() => {
  load();
  loadEvaluations();
});
</script>
