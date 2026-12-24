<!--
 - SPDX-FileCopyrightText: 2022 Nextcloud GmbH and Nextcloud contributors
 - SPDX-License-Identifier: AGPL-3.0-or-later
-->

<script setup lang="ts">
import { showSuccess } from '@nextcloud/dialogs'
import { loadState } from '@nextcloud/initial-state'
import { t } from '@nextcloud/l10n'
import { computed, ref } from 'vue'
import NcInputField from '@nextcloud/vue/components/NcInputField'
import NcSettingsSection from '@nextcloud/vue/components/NcSettingsSection'
import IconCheck from 'vue-material-design-icons/Check.vue'
import IconClipboard from 'vue-material-design-icons/ContentCopy.vue'

// PeerMind branding: the instance name instead of the software name, and no social
// media or website buttons that advertise the software's Federated Cloud.
const productName = window.OC.theme.name
const cloudId = loadState<string>('federatedfilesharing', 'cloudId')
const docUrlFederated = loadState<string>('federatedfilesharing', 'docUrlFederated')

const isCopied = ref(false)

const copyLinkTooltip = computed(() => isCopied.value
	? t('federatedfilesharing', 'Cloud ID copied')
	: t('federatedfilesharing', 'Copy'))

/**
 *
 */
async function copyCloudId(): Promise<void> {
	try {
		await navigator.clipboard.writeText(cloudId)
		showSuccess(t('federatedfilesharing', 'Cloud ID copied'))
	} catch {
		// no secure context or really old browser - need a fallback
		window.prompt(t('federatedfilesharing', 'Clipboard not available. Please copy the cloud ID manually.'), cloudId)
	}
	isCopied.value = true
	showSuccess(t('federatedfilesharing', 'Copied!'))
	setTimeout(() => {
		isCopied.value = false
	}, 2000)
}
</script>

<template>
	<NcSettingsSection
		:name="t('federatedfilesharing', 'Federated Cloud')"
		:description="t('federatedfilesharing', 'You can share with anyone who uses a {productName} server or other Open Cloud Mesh (OCM) compatible servers and services! Just put their Federated Cloud ID in the share dialog. It looks like person@cloud.example.com', { productName })"
		:docUrl="docUrlFederated">
		<NcInputField
			class="federated-cloud__cloud-id"
			readonly
			:label="t('federatedfilesharing', 'Your Federated Cloud ID')"
			:modelValue="cloudId"
			:success="isCopied"
			showTrailingButton
			:trailingButtonLabel="copyLinkTooltip"
			@trailingButtonClick="copyCloudId">
			<template #trailing-button-icon>
				<IconCheck v-if="isCopied" :size="20" fillColor="var(--color-border-success)" />
				<IconClipboard v-else :size="20" />
			</template>
		</NcInputField>
	</NcSettingsSection>
</template>

<style lang="scss" scoped>
	.federated-cloud__cloud-id {
		max-width: 300px;
	}
</style>
