<template>
    <modal
        :model-value="show"
        size="lg"
        auto-focus
        :backdrop="null"
        @update:model-value="$emit('cancel')"
    >
        <alerts
            :alerts="alerts"
            @dismiss="$emit('dismiss-alert', $event)"
        />
        <vue-form-generator
            :schema="schema"
            :model="migrateModel"
            :options="formOptions"
            @validated="validated"
        />
      <template #header>
            <h4 class="modal-title">
                Migrate {{ formatType(migrateModel.submitType) }} to {{ formatType(migrateModel.toType) }}
            </h4>
      </template>
      <template #footer>
            <btn @click.native="$emit('cancel')">Cancel</btn>
            <btn
                :disabled="JSON.stringify(migrateModel) === JSON.stringify(originalMigrateModel)"
                type="warning"
                @click.native="$emit('reset')"
            >
                Reset
            </btn>
            <btn
                type="success"
                :disabled="invalidForm"
                @click.native="$emit('confirm')"
            >
                Migrate
            </btn>
        </template>
    </modal>
</template>
<script>
import Alert from "@/components/Alerts.vue";
import {Btn,Modal} from "uiv";

export default {
  components: {
    alerts: Alert,
    btn: Btn,
    modal: Modal
  },
    props: {
        show: {
            type: Boolean,
            default: false,
        },
        schema: {
            type: Object,
            default: () => {return {}},
        },
        migrateModel: {
            type: Object,
            default: () => {return {}},
        },
        originalMigrateModel: {
            type: Object,
            default: () => {return {}},
        },
        formatType: {
            type: Function,
            default: (type) => {return type},
        },
        alerts: {
            type: Array,
            default: () => {return []}
        },
    },
    data () {
        return {
            formOptions: {
                validateAfterChanged: true,
                validationErrorClass: "has-error",
                validationSuccessClass: "success"
            },
            invalidForm: true,
        }
    },
    methods: {
        validated(isValid, errors) {
            this.invalidForm = !(
                isValid
                && this.migrateModel.primary
                && this.migrateModel.secondary
            )
        },
    }
}
</script>
