<script lang="ts">
	import { getContext } from 'svelte';

	import { updateUserSettings } from '$lib/apis/users';
	import { WEBUI_API_BASE_URL } from '$lib/constants';
	import { config, models as _models, settings } from '$lib/stores';

	import Modal from '$lib/components/common/Modal.svelte';
	import Sparkles from '$lib/components/icons/Sparkles.svelte';
	import Star from '$lib/components/icons/Star.svelte';

	const i18n = getContext('i18n');

	export let title = 'PE Assistant';
	export let onActivateModel: (model: any) => void = () => {};

	let pinnedModelIds = [];
	let pinnedModels = [];
	let recommendedAgents = [];
	let showAgentModal = false;
	let selectedAgent = null;

	const toggleFavoriteModel = async (modelId: string) => {
		const nextPinnedModels = pinnedModelIds.includes(modelId)
			? pinnedModelIds.filter((id) => id !== modelId)
			: [...new Set([...pinnedModelIds, modelId])];

		settings.set({ ...$settings, pinnedModels: nextPinnedModels });
		await updateUserSettings(localStorage.token, {
			ui: { ...$settings, pinnedModels: nextPinnedModels }
		});
	};

	const openAgentModal = (model) => {
		selectedAgent = model;
		showAgentModal = true;
	};

	const activateAgent = (model) => {
		showAgentModal = false;
		onActivateModel(model);
	};

	$: pinnedModelIds = $settings?.pinnedModels ?? [];

	$: pinnedModels = pinnedModelIds
		.map((id) => $_models.find((model) => model.id === id))
		.filter((model) => model && !(model?.info?.meta?.hidden ?? false));

	$: {
		const configuredPinnedModels = ($config?.default_pinned_models ?? '')
			.split(',')
			.map((id) => id.trim())
			.filter(Boolean);

		const preferredIds = [
			...pinnedModelIds,
			...($settings?.models ?? []),
			...configuredPinnedModels,
			...($_models ?? []).map((model) => model.id)
		];

		const seen = new Set();
		recommendedAgents = preferredIds
			.map((id) => $_models.find((model) => model.id === id))
			.filter((model) => {
				if (!model?.id || seen.has(model.id) || (model?.info?.meta?.hidden ?? false)) {
					return false;
				}

				seen.add(model.id);
				return true;
			})
			.slice(0, 4);
	}
</script>

<div class="w-full max-w-5xl mx-auto px-3 @sm:px-6 pt-6 pb-3 font-primary">
	<div class="flex flex-col items-center text-center">
		<div class="flex items-center gap-3 text-sky-600">
			<div
				class="flex size-12 items-center justify-center rounded-2xl bg-sky-50 shadow-sm shadow-sky-100 dark:bg-sky-500/10 dark:shadow-none"
			>
				<Sparkles className="size-6" strokeWidth="1.9" />
			</div>

			<div class="text-4xl @sm:text-5xl font-semibold tracking-tight">
				{title}
			</div>
		</div>

		<div class="mt-3 max-w-xl text-sm text-gray-500 dark:text-gray-400">
			{$i18n.t('Choose a favorite or agent to start a conversation.')}
		</div>
	</div>

	<div class="mt-8 space-y-7 text-left">
		<section>
			<div class="text-sm font-semibold text-gray-900 dark:text-gray-100">
				{$i18n.t('Favorites')}
			</div>

			{#if pinnedModels.length > 0}
				<div class="mt-3 flex flex-wrap gap-2">
					{#each pinnedModels as model}
						<button
							class="inline-flex items-center gap-2 rounded-full border border-gray-200 bg-gray-50 px-3 py-1.5 text-sm text-gray-700 transition hover:border-sky-300 hover:bg-sky-50 hover:text-sky-700 dark:border-gray-800 dark:bg-gray-900 dark:text-gray-300 dark:hover:border-sky-700 dark:hover:bg-sky-500/10 dark:hover:text-sky-300"
							on:click={() => onActivateModel(model)}
						>
							<img
								src={`${WEBUI_API_BASE_URL}/models/model/profile/image?id=${model.id}&lang=${$i18n.language}`}
								class="size-4 rounded-full"
								alt={model.name ?? model.id}
								on:error={(e) => {
									e.currentTarget.src = '/favicon.png';
								}}
							/>
							<span class="line-clamp-1">{model.name ?? model.id}</span>
						</button>
					{/each}
				</div>
			{:else}
				<div
					class="mt-3 rounded-3xl border border-dashed border-gray-200 bg-gray-50/80 px-4 py-4 text-sm text-gray-500 dark:border-gray-800 dark:bg-gray-900/60 dark:text-gray-400"
				>
					{$i18n.t('Pin agents below to keep them in the sidebar and in favorites.')}
				</div>
			{/if}
		</section>

		<section>
			<div class="text-sm font-semibold text-gray-900 dark:text-gray-100">
				{$i18n.t('Recommended Agents')}
			</div>
			<div class="mt-1 text-xs text-gray-400 dark:text-gray-500">
				{$i18n.t('These cards are generated from your available models.')}
			</div>

			{#if recommendedAgents.length > 0}
				<div class="mt-3 grid gap-3 @md:grid-cols-2">
					{#each recommendedAgents as model}
						<div
							class="group rounded-3xl border border-gray-200/80 bg-white/85 p-4 text-left shadow-sm transition hover:-translate-y-0.5 hover:border-sky-300 hover:shadow-md dark:border-gray-800 dark:bg-gray-900/70 dark:hover:border-sky-700"
						>
							<div class="flex items-start justify-between gap-3">
								<button
									class="flex flex-1 items-start gap-3 text-left"
									on:click={() => openAgentModal(model)}
								>
									<img
										src={`${WEBUI_API_BASE_URL}/models/model/profile/image?id=${model.id}&lang=${$i18n.language}`}
										class="mt-0.5 size-11 rounded-2xl object-cover bg-sky-50 dark:bg-sky-500/10"
										alt={model.name ?? model.id}
										on:error={(e) => {
											e.currentTarget.src = '/favicon.png';
										}}
									/>

									<div>
										<div class="flex items-center gap-2">
											<div class="font-semibold text-gray-900 dark:text-gray-100">
												{model.name ?? model.id}
											</div>
											{#if pinnedModelIds.includes(model.id)}
												<Star className="size-3.5 text-amber-400" />
											{/if}
										</div>

										<div
											class="mt-1 text-sm leading-5 text-gray-500 dark:text-gray-400 line-clamp-3"
										>
											{model?.info?.meta?.description ??
												$i18n.t('No model description is available yet.')}
										</div>

										<div
											class="mt-2 text-xs uppercase tracking-[0.2em] text-gray-400 dark:text-gray-500"
										>
											{model?.info?.meta?.user?.name ?? model?.owned_by ?? 'MODEL'}
										</div>
									</div>
								</button>

								<button
									class="flex size-9 shrink-0 items-center justify-center rounded-2xl border border-gray-200 text-gray-400 transition hover:border-amber-300 hover:text-amber-500 dark:border-gray-800 dark:text-gray-500 dark:hover:border-amber-700 dark:hover:text-amber-400"
									aria-label={pinnedModelIds.includes(model.id)
										? $i18n.t('Remove from favorites')
										: $i18n.t('Add to favorites')}
									on:click|stopPropagation={() => {
										toggleFavoriteModel(model.id);
									}}
									type="button"
								>
									<Star
										className={`size-4 ${pinnedModelIds.includes(model.id) ? 'text-amber-400' : ''}`}
									/>
								</button>
							</div>
						</div>
					{/each}
				</div>
			{:else}
				<div
					class="mt-3 rounded-3xl border border-dashed border-gray-200 bg-gray-50/80 px-4 py-4 text-sm text-gray-500 dark:border-gray-800 dark:bg-gray-900/60 dark:text-gray-400"
				>
					{$i18n.t('No visible models are available for recommendation.')}
				</div>
			{/if}
		</section>
	</div>
</div>

{#if selectedAgent}
	<Modal bind:show={showAgentModal} size="md">
		<div class="px-5 py-5">
			<div class="flex items-start gap-4">
				<img
					src={`${WEBUI_API_BASE_URL}/models/model/profile/image?id=${selectedAgent.id}&lang=${$i18n.language}`}
					class="size-16 rounded-3xl object-cover bg-sky-50 dark:bg-sky-500/10"
					alt={selectedAgent.name ?? selectedAgent.id}
					on:error={(e) => {
						e.currentTarget.src = '/favicon.png';
					}}
				/>

				<div class="min-w-0 flex-1">
					<div class="flex items-center gap-2">
						<h2 class="text-xl font-semibold text-gray-900 dark:text-gray-100">
							{selectedAgent.name ?? selectedAgent.id}
						</h2>
						{#if pinnedModelIds.includes(selectedAgent.id)}
							<Star className="size-4 text-amber-400" />
						{/if}
					</div>

					<div class="mt-1 text-sm text-gray-500 dark:text-gray-400">
						{selectedAgent?.info?.meta?.user?.name ?? selectedAgent?.owned_by ?? 'MODEL'}
					</div>
				</div>
			</div>

			<div
				class="mt-5 rounded-3xl bg-gray-50 px-4 py-4 text-sm leading-6 text-gray-600 dark:bg-gray-850 dark:text-gray-300"
			>
				{selectedAgent?.info?.meta?.description ??
					$i18n.t('No model description is available yet.')}
			</div>

			<div class="mt-5 flex items-center justify-between gap-3">
				<button
					class="rounded-2xl border border-gray-200 px-4 py-2 text-sm text-gray-600 transition hover:border-amber-300 hover:text-amber-500 dark:border-gray-800 dark:text-gray-300 dark:hover:border-amber-700 dark:hover:text-amber-400"
					on:click={() => toggleFavoriteModel(selectedAgent.id)}
					type="button"
				>
					{pinnedModelIds.includes(selectedAgent.id)
						? $i18n.t('Remove from favorites')
						: $i18n.t('Add to favorites')}
				</button>

				<button
					class="rounded-2xl bg-sky-600 px-4 py-2 text-sm font-medium text-white transition hover:bg-sky-500"
					on:click={() => activateAgent(selectedAgent)}
					type="button"
				>
					{$i18n.t('Start chat')}
				</button>
			</div>
		</div>
	</Modal>
{/if}
