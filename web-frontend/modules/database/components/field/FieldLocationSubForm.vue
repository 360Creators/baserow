<template>
  <FormGroup
    required
    small-label
    :label="$t('fieldLocationSubForm.locationType')"
    :error="fieldHasErrors('location_type')"
  >
    <Dropdown
      v-model="v$.values.location_type.$model"
      class="dropdown--floating"
      :show-search="false"
      :fixed-items="true"
      :error="fieldHasErrors('location_type')"
      @hide="v$.values.location_type.$touch"
    >
      <DropdownItem
        :name="$t('fieldLocationSubForm.point')"
        value="point"
      ></DropdownItem>
      <DropdownItem
        :name="$t('fieldLocationSubForm.polygon')"
        value="polygon"
      ></DropdownItem>
    </Dropdown>
  </FormGroup>
</template>

<script>
import { required } from '@vuelidate/validators'
import { useVuelidate } from '@vuelidate/core'
import form from '@baserow/modules/core/mixins/form'
import fieldSubForm from '@baserow/modules/database/mixins/fieldSubForm'

export default {
  name: 'FieldLocationSubForm',
  mixins: [form, fieldSubForm],
  setup() {
    return { v$: useVuelidate({ $lazy: true }) }
  },
  data() {
    return {
      allowedValues: ['location_type'],
      values: {
        location_type: 'point',
      },
    }
  },
  validations() {
    return {
      values: {
        location_type: { required },
      },
    }
  },
}
</script>
