<script lang="ts">
  import type { TalkSendOptions } from "../shared/quickReplies.ts";
  import { onMount, tick } from "svelte";
  import ProjectStage from "../project/ProjectStage.svelte";
  import type { PhonePresentation, ProjectStageContext } from "../project/projectStage";
  import { formatStoryDateCompact } from "../shared/storyDate";
  import { isAppId, isProjectAppId } from "../shared/appRegistry.ts";
  import { deviceViewFor } from "./system/deviceView.ts";
  import BrowserApp from "./apps/BrowserApp.svelte";
  import CalendarApp from "./apps/CalendarApp.svelte";
  import ChatApp from "./apps/ChatApp.svelte";
  import MailApp from "./apps/MailApp.svelte";
  import MessagesApp from "./apps/MessagesApp.svelte";
  import NotesApp from "./apps/NotesApp.svelte";
  import PhoneApp from "./apps/PhoneApp.svelte";
  import RadioApp from "./apps/RadioApp.svelte";
  import AlbumApp from "./apps/PhotosApp.svelte";
  import { clearTalkDelaySeenMessagesForMemoryKey } from "./apps/talkDelaySeenStorage";
  import { talkMessageDisplayTime } from "./apps/talkMessageTime.ts";
  import { talkDisplayTimeLabel } from "../shared/talkDisplayTime.ts";
  import { demoDeviceStateGenerated as demoDeviceState } from "./generated/demoDeviceState.generated";
  import { demoProjectConstantsGenerated as projectConstants } from "./generated/demoProjectConstants.generated";
  import type {
    AppId,
    AssistantMessage,
    TransientAssistantMessage,
    BrowserTabItem,
    CalendarEvent,
    ChatAppMessage,
    ChatAppThread,
    SearchAgentSearchResult,
    SearchAgentTalkView,
    DeviceState,
    IncomingCallItem,
    LockedAttachment,
    MailItem,
    Message,
    MessageAttachment,
    MessageThread,
    NotificationItem,
    NoteItem,
    PendingShareDraft,
    PhotoItem,
    RadioEpisodeItem,
    ScenarioContentMeta,
    TalkInputState,
    TalkShareTarget
  } from "./scenario-runtime/types";
  import { trackClientError, trackEvent } from "./system/analytics";
  import { createAppCatalog, type AppCatalogItem } from "./system/appCatalog";
  import { safeLocalStorage, safeSessionStorage } from "./system/browserStorage";
  import { isMemoryStorage } from "./system/clientStorage.ts";
  import { appReturnUrl, isAppEntryPath } from "./system/resourceUrls.ts";
  import {
    BROWSER_PLAYER_CLEARED_EVENT,
    BROWSER_PLAYER_STORAGE_ERROR_EVENT,
    isBrowserPlayerStorageError,
    loadBrowserPlayerMarker,
    loadCachedBrowserPlayerState
  } from "./system/clientPlayerStorage.ts";
  import {
    goBackInPhoneHistory,
    consumePhoneHistoryPop,
    currentPhoneHistoryState,
    phoneHistoryMarkerFrom,
    phoneHistoryStateFrom,
    pushPhoneHistoryRoute,
    replacePhoneHistoryRoute,
    replacePhoneHistoryView,
    savePhoneHistoryViewBeforePop,
    samePhoneHistoryPage,
    samePhoneHistoryRoute,
    type BrowserPageHistory,
    type PhoneHistoryRoute,
    type PhoneHistoryState,
    type PhoneHistoryView
  } from "./system/phoneHistory";
  import { capturePhoneHistoryScroll, restorePhoneHistoryScroll } from "./system/phoneHistoryScroll";
  import { browserPageAtStart, browserTabContentId, initialBrowserPage } from "./system/browserPages.ts";
  import { localPlayerMemoryKey, playerSessionChanged } from "./system/playerSession";
  import AllClearOverlay from "./system/AllClearOverlay.svelte";
  import GameOverOverlay from "./system/GameOverOverlay.svelte";
  import HomeScreen from "./system/HomeScreen.svelte";
  import LockScreen from "./system/LockScreen.svelte";
  import NoiseOverlay from "./system/NoiseOverlay.svelte";
  import NotificationShade from "./system/NotificationShade.svelte";
  import NotificationToast from "./system/NotificationToast.svelte";
  import PhoneFrame from "./system/PhoneFrame.svelte";
  import PhoneStage from "./system/PhoneStage.svelte";
  import PresentationEffectOverlay from "./system/PresentationEffectOverlay.svelte";
  import ProjectAppHost from "./system/ProjectAppHost.svelte";
  import GlobalErrorScreen from "./system/GlobalErrorScreen.svelte";
  import PlayerPasscodeScreen from "./system/PlayerPasscodeScreen.svelte";
  import StartConfirmationScreen from "./system/StartConfirmationScreen.svelte";
  import {
    albumMediaAddedAssistantKey,
    assistantHiddenByComposerPhotoDraft,
    clearAlbumAssistantStateForPhotoDraft,
    selectAssistantSurfaceMessage
  } from "./system/albumAssistantUiState";
  import { assistantNoticeTriggers, hasAssistantCandidate, selectAssistantMessage, type AssistantNotice } from "../shared/assistantMessages";
  import {
    clearTranscriptStorage,
    loadPlayerState,
    recordContentMediaObserved,
    recordContentOpened,
    recordScenarioEvent,
    resetPlayerState,
    sendTalkMessage,
    submitRadioForm,
    startSession,
    unlockContent,
    verifyDevicePin,
    verifyAccessCode,
    openMessageLink,
    playerMode,
    type AllClearPayload,
    type GameOverPayload,
    type GameOverTalkMessage,
    type PlayerState,
    type PresentationPayload,
    type PresentationResponse,
    type TalkReadCursorPayload
  } from "./system/playerApi";
  import {
    installAudioUnlockListeners,
    playAudio,
    preloadAudioSegments,
    stopAudioPlayback,
    type AudioPlaybackCue,
    type AudioPlaybackSegment
  } from "./system/audioEngine";
  import {
    defaultUiState,
    clearStartConfirmation,
    hasStartConfirmation,
    loadUiState,
    saveStartConfirmation,
    saveUiState,
    type PersistedUiState
  } from "./system/progress";

  const pinLength = import.meta.env.DEV || import.meta.env.VITE_XSTORYPHONE_DEV_PIN === "true" ? 4 : 8;
  const queryParams = new URLSearchParams(window.location.search);
  const holdScreenEnabled = import.meta.env.VITE_XSTORYPHONE_HOLD_SCREEN === "true";
  const holdScreenBypassed = queryParams.has("force");
  const qaMode = (import.meta.env.DEV || import.meta.env.VITE_XSTORYPHONE_QA_MODE === "true") && queryParams.get("qa") === "all";
  const localQaMode = qaMode;
  const qaAppId = appIdFromQuery(queryParams.get("app"));
  const qaView = queryParams.get("view") ?? "";
  const qaFocusContentId = queryParams.get("focus") ?? "";
  const qaStressContent = queryParams.get("density") === "stress";
  const qaGeneratedAudioReady = queryParams.get("ai") !== "form";
  const qaRadioPlaybackBlocked = queryParams.get("playback") === "blocked";
  const qaRadioFormDisabled = queryParams.get("form") === "disabled";
  type DeviceLockMethod = "player-passcode" | "fixed-pin" | "none";
  const publicProjectSettings: Readonly<Record<string, unknown>> = projectConstants;
  const browserAccessCodeRequired = playerMode === "browser" && publicProjectSettings["player.access_code"] === "required";
  const configuredDeviceLockMethod = String(projectConstants["device.lock_method"] ?? "none") as DeviceLockMethod;
  const deviceLockMethod: DeviceLockMethod = qaMode && qaView === "lock" && configuredDeviceLockMethod === "none"
    ? "fixed-pin"
    : configuredDeviceLockMethod;
  const fixedPinLength = Number(projectConstants["device.lock_pin_length"] ?? 0);
  const lockScreenPinLength = deviceLockMethod === "fixed-pin" ? fixedPinLength || 4 : pinLength;
  const initialDeviceLocked = deviceLockMethod !== "none";
  const PLAYER_STATE_CACHE_KEY = "xstoryphone.player-state-cache";
  const PLAYER_STATE_CACHE_VERSION = 12;
  const CLIENT_RUNTIME_REVISION = String(projectConstants["client.runtime_revision"] ?? "");
  const FORCE_RELOAD_STORAGE_KEY = "xstoryphone.force-reload-revision";
  const RESET_FOR_TESTING_PATH_SUFFIX = "/reset-for-testing";
  const LOGOUT_PATH_SUFFIX = "/logout";
  const resetForTestingEnabled = import.meta.env.DEV || import.meta.env.VITE_XSTORYPHONE_RESET_FOR_TESTING === "true";
  const shadeProtectionAction = resetForTestingEnabled ? "reset" : deviceLockMethod === "none" ? "none" : "lock";
  const PLAYER_STATE_HOME_REFRESH_INTERVAL_MS = 2 * 60 * 1000;
  const SCENARIO_WAKE_TIMER_MIN_MS = 500;
  const SCENARIO_WAKE_TIMER_MAX_MS = 2_147_483_647;
  const PROGRESSION_RETRY_DELAYS_MS = [1_000, 3_000] as const;
  const incomingCallBellAudioUrl = "/system/incoming-call-bell.wav";
  const photoMessagePattern = /^photo:([a-zA-Z0-9_:-]+)$/;
  const shareMessagePattern = /^share:([a-zA-Z0-9_:-]+)$/;
  const GAME_OVER_OVERLAY_MIN_DELAY_MS = 1400;
  const GAME_OVER_OVERLAY_PADDING_MS = 900;
  const GAME_OVER_OVERLAY_MAX_DELAY_MS = 9000;
  const GAME_OVER_RETURN_BLACKOUT_MIN_MS = 240;
  const ALL_CLEAR_RETURN_WHITEOUT_MIN_MS = 280;
  const ALL_CLEAR_LABEL = "そして、数時間後……";
  const RADIO_PLAYBACK_PROGRESS_INTERVAL_MS = 250;
  const TALK_INITIAL_DATE_LABEL = formatStoryDateCompact(projectConstants["device.date"]);
  type TalkKind = "sms" | "chat";
  type PendingTalkMessage = GameOverTalkMessage & { displayTime?: string };
  type ReplyDelayAnchor = {
    waiting: boolean;
  };
  type DisplayedTalkTarget = {
    appId: "messages" | "chat";
    contentId: string;
  };
  type TalkBackLinkAppId = DisplayedTalkTarget["appId"];
  type TemporaryTalkBackLink = {
    sourceAppId: TalkBackLinkAppId;
    targetAppId: AppId;
  };
  type RadioPlaybackState = {
    itemId: string;
    contentId: string;
    audioKey: string;
    currentMs: number;
    durationMs: number;
    active: boolean;
    requestId: number;
  };
  type RadioPlaybackStartRequest = {
    item: RadioEpisodeItem;
    audioKey: string;
    segments: AudioPlaybackSegment[];
    cues: AudioPlaybackCue[];
  };
  type StartedSession = {
    sessionToken: string;
    playerState: PlayerState;
  } & PresentationResponse;
  const TALK_BACK_LINK_LABELS: Record<TalkBackLinkAppId, string> = {
    messages: "メッセージ",
    chat: "チャット"
  };
  // 一覧と詳細を持つアプリ。ホームから開くと、前者は一覧、後者は前回または先頭の項目から始まる。
  const LIST_START_APP_IDS: readonly AppId[] = ["notes", "mail", "photos", "phone"];
  const DETAIL_START_APP_IDS: readonly AppId[] = ["messages", "chat", "browser"];
  type DisplayedContent = {
    appId: AppId;
    contentId: string;
  };

  const persistedUiState = loadUiState();
  const browserPlayerMarker = playerMode !== "server" ? loadBrowserPlayerMarker() : undefined;
  let uiState: PersistedUiState = localQaMode
    ? {
        ...defaultUiState,
        locked: qaView === "lock",
        sessionToken: "qa-display-check"
      }
    : playerMode !== "server"
      ? {
          ...persistedUiState,
          locked: browserPlayerMarker ? persistedUiState.locked : initialDeviceLocked,
          sessionToken: browserPlayerMarker
        }
      : persistedUiState;
  if (!localQaMode && uiState.lockMethod !== deviceLockMethod) {
    uiState = { ...uiState, locked: initialDeviceLocked, lockMethod: deviceLockMethod };
  }
  if (!localQaMode) saveCurrentUiState();
  let playerState: PlayerState | null = localQaMode ? null : loadCachedPlayerState(uiState.sessionToken, uiState.locked);
  let deviceState: DeviceState = demoDeviceState;
  let activeAppId: AppId | null = qaMode && !uiState.locked && qaView !== "incoming" ? qaAppId : null;
  let shadeOpen = qaMode && qaView === "shade";
  let noiseVisible = false;
  let noiseTimer: number | undefined;
  let presentationEffectActive = false;
  let presentationEffectOverlay: {
    play(effect: Exclude<PresentationPayload["effects"][number], { type: "noise" }>): Promise<void>;
    cancel(): void;
  } | undefined;
  let presentationGeneration = 0;
  let presentationQueue: Promise<void> = Promise.resolve();
  let presentationSequenceResolve: (() => void) | null = null;
  let pendingPresentationSequenceCount = 0;
  let pendingPresentationCount = 0;
  let incomingCall: IncomingCallItem | undefined;
  let locallyCompletedIncomingCallIds: string[] = [];
  let interruptedIncomingCallId = "";
  let selectedAssistantSurface = "";
  let selectedAssistantRevision = "";
  let selectedAssistantMessage: AssistantMessage | undefined;
  let transientAssistantMessage: TransientAssistantMessage | undefined;
  let assistantNoticeSerial = 0;
  let pendingAlbumMediaAddedAssistantKeys: string[] = [];
  let focusedContentId = qaMode ? qaFocusContentId : "";
  let focusedContentRequestId = 0;
  let focusedTalkHistoryRepairId = "";
  let pendingNotificationOpen: { appId: AppId; contentId: string } | null = null;
  let inFlightContentOpenKeys: string[] = [];
  let inFlightMediaObservedKeys: string[] = [];
  let suppressedContentOpenKeys: string[] = [];
  let appModalOpen = false;
  let composerPhotoDraftByApp: Partial<Record<AppId, boolean>> = {};
  let displayedTalkTarget: DisplayedTalkTarget | null = null;
  let displayedContent: DisplayedContent | null = null;
  let browserPages: Record<string, BrowserPageHistory> = {};
  let temporaryTalkBackLink: TemporaryTalkBackLink | null = null;
  let locallySuppressedNotificationIds: string[] = [];
  let seenNotificationIds: string[] = [];
  let notificationTrackingInitialized = false;
  let notificationToast: NotificationItem | null = null;
  let notificationToastTimer: number | undefined;
  let temporaryTalkMessages: GameOverTalkMessage[] = [];
  let pendingTalkMessages: PendingTalkMessage[] = [];
  let replyDelayAnchorsByThread: Record<string, ReplyDelayAnchor> = {};
  let pendingTalkMessageCounter = 0;
  let lastPlayerStateRefreshRequestedAt = 0;
  let scenarioWakeTimer: number | undefined;
  let scenarioWakeTimerKey = "";
  let scenarioWakeGeneration = 0;
  let backgroundScenarioEventQueue: Promise<unknown> = Promise.resolve();
  let playerOperationGeneration = 0;
  let gameOverVisible = qaMode && qaView === "game-over";
  let gameOverReturning = false;
  let gameOverTalk: { talkId: string; kind: "sms" | "chat" } | null = null;
  let gameOverReasonMessage = gameOverVisible ? queryParams.get("reason") ?? "" : "";
  let gameOverOverlayTimer: number | undefined;
  let allClearVisible = qaMode && qaView === "all-clear";
  let allClearReturning = false;
  let allClearTarget: AllClearPayload["target"] | null = null;
  let allClearAutoplay = allClearVisible;
  let allClearOverlayTimer: number | undefined;
  let radioAutoplayContentId = "";
  let radioAutoplayRequestId = 0;
  let radioPlaybackFocusRequestId = 0;
  let radioPlayback: RadioPlaybackState = emptyRadioPlaybackState();
  let radioPlaybackLoadingItemId = "";
  let radioPlaybackSerial = 0;
  let lastRadioPlaybackProgressAt = 0;
  let pendingShareDraft: PendingShareDraft | null = null;
  let shareDraftRequestId = 0;
  let phoneHistoryScope = crypto.randomUUID();
  let phoneHistoryReady = false;
  let phoneHistoryNavigationId = 0;
  let searchAgentCloseRequestId = 0;
  let searchAgentOpen = false;
  let searchAgentScrollPosition: PhoneHistoryView["searchAgent"];
  let searchAgentRestoreRequest: { id: number; open: boolean; scrollTop?: number; visibleMessageCount?: number } | null = null;
  let searchAgentRestoreRequestId = 0;
  let phoneHistorySurface: HTMLDivElement | null = null;
  let phoneHistoryViewRestoring = false;
  let phoneHistoryScrollCleanup: (() => void) | undefined;
  let contentNavigationRequestId = 0;
  // 固定PINが正解する前にsession_startedや予約イベントを動かさないため、端末外で入力した値はメモリだけに置く。
  let pendingPlayerPasscode = "";
  let accessCodeEntryError = "";
  const storedStartConfirmationDone = hasStartConfirmation();
  let startConfirmationDone = localQaMode || (
    storedStartConfirmationDone
    && !(playerMode !== "server" && deviceLockMethod === "none" && !uiState.sessionToken)
  );
  let globalErrorVisible = false;
  let globalErrorMessage = "";
  let globalErrorSupportCode = "AP-CLIENT";
  let projectStageContext: ProjectStageContext;

  $: holdScreenRequired = !localQaMode && holdScreenEnabled && !holdScreenBypassed;
  $: startConfirmationRequired = !localQaMode && !holdScreenRequired && !startConfirmationDone;
  $: playerPasscodeEntryRequired = (localQaMode && qaView === "passcode") || (
    !localQaMode
    && !holdScreenRequired
    && !startConfirmationRequired
    && ((playerMode === "server" && deviceLockMethod !== "player-passcode") || browserAccessCodeRequired)
    && !uiState.sessionToken
    && !pendingPlayerPasscode
  );
  $: outOfGameVisible = globalErrorVisible || holdScreenRequired || startConfirmationRequired || playerPasscodeEntryRequired;
  $: projectStageContext = {
    playerReady: Boolean(uiState.sessionToken),
    playerState,
    projectState: playerState?.projectState ?? {},
    deviceView,
    dispatchScenarioEvent: dispatchProjectScenarioEvent,
    unlockContent: unlockProjectContent
  };
  $: if (displayedTalkTarget && activeAppId !== displayedTalkTarget.appId) {
    displayedTalkTarget = null;
  }
  $: if (displayedContent && activeAppId !== displayedContent.appId) {
    displayedContent = null;
  }
  $: syncDisplayedTalkNotificationSuppression(playerState?.visibleDeviceState.notifications ?? [], displayedTalkTarget);
  $: deviceState = applyLocalTalkReadCursors(
    mergePlayerState(
      demoDeviceState,
      playerState,
      pendingTalkMessages,
      temporaryTalkMessages,
      displayedTalkTarget,
      locallySuppressedNotificationIds
    ),
    uiState.localTalkReadCursors
  );
  $: apps = createAppCatalog(deviceState.apps);
  $: unreadAppIds = unreadAppIdsForDeviceState(deviceState);
  $: activeApp = activeAppId ? apps.find((app) => app.id === activeAppId && app.available) : null;
  $: if (activeAppId !== "messages" && activeAppId !== "chat" && activeAppId !== "radio" && appModalOpen) {
    appModalOpen = false;
  }
  $: stateIncomingCall = deviceState.incomingCall && !locallyCompletedIncomingCallIds.includes(deviceState.incomingCall.id)
    ? deviceState.incomingCall
    : undefined;
  $: activeIncomingCall = incomingCall ?? stateIncomingCall;
  $: deviceView = deviceViewFor({
    locked: uiState.locked,
    appId: activeApp?.id ?? null,
    searchAgentOpen,
    notificationShadeOpen: shadeOpen,
    incomingCallActive: Boolean(activeIncomingCall),
    effectActive: pendingPresentationCount > 0 || noiseVisible || presentationEffectActive
      || gameOverVisible || gameOverReturning || allClearVisible || allClearReturning
  });
  $: if (activeIncomingCall?.id && activeIncomingCall.id !== interruptedIncomingCallId) {
    interruptedIncomingCallId = activeIncomingCall.id;
    requestSearchAgentClose({ recordHistory: true });
    stopBackgroundMediaPlayback();
    // 着信画面を最優先にし、演出中でも直ちに操作可能な状態へ戻す。
    cancelPresentations();
  } else if (!activeIncomingCall && interruptedIncomingCallId) {
    interruptedIncomingCallId = "";
  }
  $: routeKey = holdScreenRequired
    ? "hold-screen"
    : startConfirmationRequired
      ? "start-confirmation"
      : playerPasscodeEntryRequired
        ? "player-passcode"
        : uiState.locked
          ? "lock"
          : activeApp?.id ?? "home";
  $: visibleTalkBackLink =
    temporaryTalkBackLink && activeApp?.id === temporaryTalkBackLink.targetAppId && !shadeOpen && !uiState.locked
      ? temporaryTalkBackLink
      : null;
  $: if (temporaryTalkBackLink && activeApp?.id !== temporaryTalkBackLink.targetAppId) {
    temporaryTalkBackLink = null;
  }
  $: assistantSurfaceKey = activeApp?.id ?? "home";
  $: updateSelectedAssistantMessage(assistantSurfaceKey, playerState?.revision ?? deviceState.revision, playerState?.assistantMessages ?? []);
  $: assistantSurfaceMessage = selectAssistantSurfaceMessage(transientAssistantMessage, selectedAssistantMessage);
  $: searchAgentTalkView = searchAgentTalkViewFor(playerState);
  $: updateNotificationToast(deviceState.notifications);
  $: syncScenarioWakeTimer(
    playerState?.nextScenarioWakeAt ?? null,
    uiState.sessionToken,
    uiState.locked,
    outOfGameVisible || pendingPresentationSequenceCount > 0 || presentationSequenceResolve !== null
  );

  onMount(() => {
    initializePhoneHistory();
    const removeAudioUnlockListeners = installAudioUnlockListeners();
    const handleWindowError = (event: ErrorEvent) => {
      if (isAudioCleanupError(event.error ?? event.message)) {
        event.preventDefault();
        console.warn("[audio:cleanup]", event.error ?? event.message);
        return;
      }
      if (isResizeObserverLoopNotice(event)) {
        event.preventDefault();
        console.warn("[layout:resize-observer]", event.message);
        return;
      }

      trackClientError({
        kind: "window_error",
        reason: event.error ?? event.message,
        filename: event.filename,
        lineno: event.lineno,
        colno: event.colno
      });
      showGlobalError(event.error ?? event.message, {
        supportCode: isBrowserPlayerStorageError(event.error) ? "AP-STORAGE" : "AP-CLIENT"
      });
    };
    const handleUnhandledRejection = (event: PromiseRejectionEvent) => {
      if (isAudioCleanupError(event.reason)) {
        event.preventDefault();
        console.warn("[audio:cleanup]", event.reason);
        return;
      }

      trackClientError({
        kind: "unhandled_rejection",
        reason: event.reason
      });
      showGlobalError(event.reason, {
        supportCode: isBrowserPlayerStorageError(event.reason) ? "AP-STORAGE" : "AP-PROMISE"
      });
    };
    const handleBrowserPlayerStorageError = (event: Event) => {
      const error = event instanceof CustomEvent ? event.detail : event;
      trackClientError({ kind: "storage_error", reason: error });
      showGlobalError(error, { supportCode: "AP-STORAGE" });
    };
    const handleBrowserPlayerCleared = () => clearUnauthorizedPlayerUi();

    window.addEventListener("error", handleWindowError);
    window.addEventListener("unhandledrejection", handleUnhandledRejection);
    window.addEventListener(BROWSER_PLAYER_STORAGE_ERROR_EVENT, handleBrowserPlayerStorageError);
    window.addEventListener(BROWSER_PLAYER_CLEARED_EVENT, handleBrowserPlayerCleared);
    window.addEventListener("popstate", handlePhoneHistoryPop);

    if (qaMode) {
      void loadQaPlayerState();
    } else if (shouldLogoutFromUrl()) {
      void logoutPlayerFromUrl();
    } else if (shouldResetPlayerStateFromUrl()) {
      void resetPlayerStateFromUrl();
    } else if (holdScreenRequired) {
      clearScenarioWakeTimer();
    } else if (!startConfirmationRequired && uiState.sessionToken && !uiState.locked) {
      void refreshPlayerStateWithRetry(uiState.sessionToken, "AP-STATE");
    }

    window.addEventListener("xstoryphone:incoming-call", handleIncomingCallEvent as EventListener);
    window.addEventListener("xstoryphone:audio-playback-complete", handleAudioPlaybackComplete as EventListener);
    window.addEventListener("xstoryphone:audio-cue-reached", handleAudioCueReached as EventListener);
    void preloadAudioSegments([{ url: incomingCallBellAudioUrl }]).catch(() => undefined);

    return () => {
      phoneHistoryScrollCleanup?.();
      removeAudioUnlockListeners();
      window.removeEventListener("error", handleWindowError);
      window.removeEventListener("unhandledrejection", handleUnhandledRejection);
      window.removeEventListener(BROWSER_PLAYER_STORAGE_ERROR_EVENT, handleBrowserPlayerStorageError);
      window.removeEventListener(BROWSER_PLAYER_CLEARED_EVENT, handleBrowserPlayerCleared);
      window.removeEventListener("popstate", handlePhoneHistoryPop);
      window.removeEventListener("xstoryphone:incoming-call", handleIncomingCallEvent as EventListener);
      window.removeEventListener("xstoryphone:audio-playback-complete", handleAudioPlaybackComplete as EventListener);
      window.removeEventListener("xstoryphone:audio-cue-reached", handleAudioCueReached as EventListener);
      clearScenarioWakeTimer();
    };
  });

  function isAudioCleanupError(reason: unknown) {
    const message = reason instanceof Error ? reason.message : typeof reason === "string" ? reason : "";
    // 着信ベルが loop した瞬間に Safari + Howler の後片付けで起きる既知問題の暫定回避。
    // 本来は audioEngine / Howler 側の loop 終了処理として根本修正する。
    return message.includes("removeEventListener");
  }

  function isResizeObserverLoopNotice(event: ErrorEvent) {
    // 届けきれなかった大きさの通知を次の描画へ回した知らせで、表示は続けられる。
    return !event.error && event.message.startsWith("ResizeObserver loop");
  }

  function showGlobalError(
    reason: unknown,
    options: { message?: string; supportCode?: string } = {}
  ) {
    if (isBrowserPlayerStorageError(reason) && reason.kind === "unauthorized") {
      options = { message: "保存データを確認できません。しばらくしてからリロードをお試しください。", supportCode: "AP-BROWSER-STATE" };
    }
    if (globalErrorVisible && ["AP-STORAGE", "AP-BROWSER-STATE", "AP-PROGRESS-SIZE"].includes(globalErrorSupportCode)) {
      return;
    }
    console.error("XStoryPhone のグローバルエラーです。", reason);
    try {
      stopBackgroundMediaPlayback();
    } catch (error) {
      console.warn("[global-error:media-stop]", error);
    }
    cancelPresentations();
    globalErrorMessage = options.message ?? "";
    globalErrorSupportCode = options.supportCode ?? "AP-CLIENT";
    globalErrorVisible = true;
    resetPhoneHistoryBoundary();
  }

  function emptyRadioPlaybackState(requestId = 0): RadioPlaybackState {
    return {
      itemId: "",
      contentId: "",
      audioKey: "",
      currentMs: 0,
      durationMs: 0,
      active: false,
      requestId
    };
  }

  function loadCachedPlayerState(sessionToken: string | undefined, locked: boolean): PlayerState | null {
    if (!sessionToken || locked) {
      return null;
    }
    if (playerMode !== "server") {
      return loadCachedBrowserPlayerState();
    }

    const rawValue = safeLocalStorage.getItem(PLAYER_STATE_CACHE_KEY);
    if (!rawValue) {
      return null;
    }

    try {
      const parsed = JSON.parse(rawValue) as { version?: unknown; sessionToken?: unknown; playerState?: PlayerState };
      if (parsed.version !== PLAYER_STATE_CACHE_VERSION || parsed.sessionToken !== sessionToken) {
        clearPlayerStateCache();
        return null;
      }

      if (
        CLIENT_RUNTIME_REVISION &&
        typeof parsed.playerState?.clientRevision === "string" &&
        parsed.playerState.clientRevision !== CLIENT_RUNTIME_REVISION
      ) {
        clearPlayerStateCache();
        return null;
      }

      return typeof parsed.playerState?.stateVersion === "number" ? parsed.playerState : null;
    } catch {
      clearPlayerStateCache();
      return null;
    }
  }

  function cachePlayerState(state: PlayerState) {
    if (playerMode !== "server" || localQaMode || !uiState.sessionToken || uiState.locked) {
      return;
    }

    safeLocalStorage.setItem(
      PLAYER_STATE_CACHE_KEY,
      JSON.stringify({
        version: PLAYER_STATE_CACHE_VERSION,
        sessionToken: uiState.sessionToken,
        playerState: state
      })
    );
  }

  function clearPlayerStateCache() {
    if (playerMode !== "server") return;
    safeLocalStorage.removeItem(PLAYER_STATE_CACHE_KEY);
  }

  function forceReloadForClientRevision(serverRevision: string) {
    // メモリ専用では自動reloadが進行を消し、reload済みの記録も保持できない。
    if (isMemoryStorage) {
      showGlobalError("client_revision_changed", { supportCode: "AP-UPDATE" });
      return;
    }
    clearPlayerStateCache();
    const reloadKey = `${CLIENT_RUNTIME_REVISION || "unknown"}:${serverRevision || "unknown"}`;
    if (safeSessionStorage.getItem(FORCE_RELOAD_STORAGE_KEY) === reloadKey) {
      showGlobalError("client_revision_reload_failed", {
        supportCode: "AP-UPDATE"
      });
      return;
    }
    if (!safeSessionStorage.setItem(FORCE_RELOAD_STORAGE_KEY, reloadKey)) {
      showGlobalError("client_revision_storage_unavailable", {
        supportCode: "AP-UPDATE"
      });
      return;
    }
    window.location.reload();
  }

  function applyPlayerState(state: PlayerState, options: { force?: boolean } = {}) {
    if (!localQaMode && CLIENT_RUNTIME_REVISION && state.clientRevision && state.clientRevision !== CLIENT_RUNTIME_REVISION) {
      forceReloadForClientRevision(state.clientRevision);
      return false;
    }
    safeSessionStorage.removeItem(FORCE_RELOAD_STORAGE_KEY);

    if (!options.force && playerState && state.stateVersion < playerState.stateVersion) {
      return false;
    }

    playerState = state;
    cachePlayerState(state);
    return true;
  }

  function isUnauthorizedFailure(result: { error: string; status?: number }) {
    // statusなしは保存が空のときにclient内で合成する失敗。HTTP応答には必ずstatusがある。
    return result.error === "unauthorized" && (result.status === 401 || result.status === undefined);
  }

  function requiresPlayerEntry(result: { error: string; status?: number }) {
    return isUnauthorizedFailure(result) || (result.status === 409 && result.error === "play_not_started");
  }

  function isBrowserProgressSizeFailure(result: { error: string; status?: number }) {
    return result.error === "browser_progress_too_large" && result.status === 500;
  }

  function applyErrorPlayerState(result: { ok: false; error: string; status?: number; playerState?: PlayerState }) {
    showBrowserProgressSizeError(result);
    if (requiresPlayerEntry(result)) {
      clearUnauthorizedPlayerUi();
      return;
    }
    if (result.playerState) {
      applyPlayerState(result.playerState);
    }
  }

  function clearUnauthorizedPlayerUi() {
    playerOperationGeneration += 1;
    const playerMemoryKey = localPlayerMemoryKey(playerMode, uiState.sessionToken);
    clearPlayerStateCache();
    if (playerMode === "server") clearTranscriptStorage();
    clearTalkDelaySeenMessagesForMemoryKey(playerMemoryKey);
    clearRuntimeState();
    playerState = null;
    if (playerMode !== "server" && deviceLockMethod === "none") {
      clearStartConfirmationForReset();
    }
    persist({
      locked: initialDeviceLocked,
      sessionToken: undefined,
      lastContentByAppId: {},
      localTalkReadCursors: {},
      pendingTalkReadCursors: {}
    });
  }

  function showBrowserProgressSizeError(result: { error: string; status?: number }) {
    if (!isBrowserProgressSizeFailure(result)) {
      return false;
    }
    showGlobalError(result.error, { supportCode: "AP-PROGRESS-SIZE" });
    return true;
  }

  async function loadQaPlayerState() {
    const { createQaIncomingCall, createQaPlayerState } = await import("./scenario-runtime/demoQaDisplayState");
    const qaState = createQaPlayerState({
      generatedAudioReady: qaGeneratedAudioReady,
      radioPlaybackBlocked: qaRadioPlaybackBlocked,
      radioFormDisabled: qaRadioFormDisabled,
      stressContent: qaStressContent
    });
    applyPlayerState(qaState, { force: true });
    // 表示確認の状態は起動後に届くため、その状態で開く画面を指定し直す。
    await tick();
    if (activeAppId) {
      focusedContentId = qaFocusContentId || appStartContentId(activeAppId);
      focusedContentRequestId += 1;
    }
    if (qaView === "all-clear") {
      const targetItem = qaState.visibleDeviceState.radioItems?.find((item) => item.form);
      allClearTarget = targetItem ? { appId: "radio", contentId: targetItem.id } : null;
    }
    if (qaView === "incoming") {
      incomingCall = createQaIncomingCall();
    }
  }

  function updateSelectedAssistantMessage(surface: string, revision: string, messages: AssistantMessage[]) {
    if (surface === selectedAssistantSurface && revision === selectedAssistantRevision) {
      return;
    }

    selectedAssistantSurface = surface;
    selectedAssistantRevision = revision;
    selectedAssistantMessage = selectAssistantMessage(messages, [`screen:${surface}`]);
  }

  function updateNotificationToast(notifications: NotificationItem[]) {
    const currentIds = notifications.map((notification) => notification.id);
    if (!notificationTrackingInitialized) {
      notificationTrackingInitialized = true;
      seenNotificationIds = currentIds;
      return;
    }

    const newNotification = notifications.find((notification) => !seenNotificationIds.includes(notification.id));
    seenNotificationIds = currentIds;
    if (!newNotification) {
      return;
    }

    notificationToast = newNotification;
    window.clearTimeout(notificationToastTimer);
    notificationToastTimer = window.setTimeout(() => {
      if (notificationToast?.id === newNotification.id) {
        notificationToast = null;
      }
    }, 4200);
  }

  function mergePlayerState(
    baseState: DeviceState,
    state: PlayerState | null,
    pendingMessages: PendingTalkMessage[],
    temporaryMessages: GameOverTalkMessage[],
    displayedNotificationTarget: DisplayedTalkTarget | null,
    suppressedNotificationIds: string[]
  ): DeviceState {
    if (!state) {
      return {
        ...baseState,
        notifications: suppressDisplayedTalkNotifications(baseState.notifications, displayedNotificationTarget, suppressedNotificationIds)
      };
    }

    const visibleBaseState = mergeVisibleDeviceState(baseState, state.visibleDeviceState ?? {});
    const availablePhotos = applyContentAvailability(visibleBaseState.photos, state, corruptPhoto);
    const availableRadioItems = applyContentAvailability(visibleBaseState.radioItems, state, corruptRadioItem);
    const availableBrowserTabs = applyContentAvailability(visibleBaseState.browserTabs, state, corruptBrowserTab);
    const messageThreads = mergeSmsMessages(
      visibleBaseState.messages,
      state,
      availablePhotos,
      availableRadioItems,
      pendingMessages,
      temporaryMessages
    );
    const chatThreads = mergeChatMessages(
      visibleBaseState.chatThreads,
      state,
      availablePhotos,
      availableRadioItems,
      pendingMessages,
      temporaryMessages
    );

    const scenarioTime = state.scenarioTime ?? {
      date: visibleBaseState.currentDate,
      timeLabel: visibleBaseState.currentTimeLabel
    };

    const availableChatThreads = applyContentAvailability(chatThreads, state, corruptChatThread);

    return {
      ...visibleBaseState,
      currentDate: scenarioTime.date,
      currentTimeLabel: scenarioTime.timeLabel,
      messages: applyContentAvailability(messageThreads, state, corruptMessageThread),
      photos: availablePhotos,
      notes: applyContentAvailability(visibleBaseState.notes, state, corruptNote),
      mails: applyContentAvailability(visibleBaseState.mails, state, corruptMail),
      calendarEvents: applyContentAvailability(visibleBaseState.calendarEvents, state, corruptCalendarEvent),
      radioItems: availableRadioItems,
      browserTabs: availableBrowserTabs,
      chatThreads: availableChatThreads,
      chatAuthGate: visibleBaseState.chatAuthGate,
      apps: visibleBaseState.apps,
      todos: state.todos ?? visibleBaseState.todos,
      callLogs: visibleBaseState.callLogs,
      notifications: suppressDisplayedTalkNotifications(visibleBaseState.notifications, displayedNotificationTarget, suppressedNotificationIds)
    };
  }

  function mergeVisibleDeviceState(baseState: DeviceState, visibleState: Partial<DeviceState>): DeviceState {
    return {
      ...baseState,
      messages: visibleState.messages ?? baseState.messages,
      photos: visibleState.photos ?? baseState.photos,
      notes: visibleState.notes ?? baseState.notes,
      mails: visibleState.mails ?? baseState.mails,
      calendarEvents: visibleState.calendarEvents ?? baseState.calendarEvents,
      callLogs: visibleState.callLogs ?? baseState.callLogs,
      browserTabs: visibleState.browserTabs ?? baseState.browserTabs,
      radioItems: visibleState.radioItems ?? baseState.radioItems,
      chatThreads: visibleState.chatThreads ?? baseState.chatThreads,
      projectApps: visibleState.projectApps ?? baseState.projectApps,
      chatAuthGate: visibleState.chatAuthGate,
      notifications: visibleState.notifications ?? baseState.notifications,
      apps: visibleState.apps ?? baseState.apps,
      todos: visibleState.todos ?? baseState.todos,
      wallpaperUrl: visibleState.wallpaperUrl ?? baseState.wallpaperUrl,
      incomingCall: visibleState.incomingCall ?? baseState.incomingCall
    };
  }

  function unreadAppIdsForDeviceState(state: DeviceState): AppId[] {
    return [
      ...(state.messages.some((thread) => thread.unread) ? (["messages"] as AppId[]) : []),
      ...(state.chatThreads.some((thread) => thread.unread) ? (["chat"] as AppId[]) : [])
    ];
  }

  function applyLocalTalkReadCursors(state: DeviceState, cursors: Record<string, string>): DeviceState {
    const messages = applyLocalTalkReadToThreads(state.messages, cursors);
    const chatThreads = applyLocalTalkReadToThreads(state.chatThreads, cursors);

    if (messages === state.messages && chatThreads === state.chatThreads) {
      return state;
    }

    return {
      ...state,
      messages,
      chatThreads
    };
  }

  function applyLocalTalkReadToThreads<T extends { id: string; unread?: boolean; messages: Array<{ id: string; sender?: string }> }>(
    threads: T[],
    cursors: Record<string, string>
  ): T[] {
    let changed = false;
    const nextThreads = threads.map((thread) => {
      if (!thread.unread || !cursors[thread.id]) {
        return thread;
      }

      const latestOtherMessageId = latestOtherTalkMessageId(thread.messages);
      if (!latestOtherMessageId || latestOtherMessageId !== cursors[thread.id]) {
        return thread;
      }

      changed = true;
      const { unread: _unread, ...readThread } = thread;
      return readThread as T;
    });

    return changed ? nextThreads : threads;
  }

  function latestOtherTalkMessageId(messages: Array<{ id: string; sender?: string }>) {
    for (let index = messages.length - 1; index >= 0; index -= 1) {
      const message = messages[index];
      if (message.sender === "other") {
        return message.id;
      }
    }

    return "";
  }

  function notificationMatchesDisplayedTalk(notification: NotificationItem, target: DisplayedTalkTarget) {
    return notification.appId === target.appId && notification.targetContentId === target.contentId;
  }

  function suppressDisplayedTalkNotifications(
    notifications: NotificationItem[],
    target: DisplayedTalkTarget | null,
    suppressedNotificationIds: string[]
  ) {
    const suppressedIds = new Set(suppressedNotificationIds);
    return notifications.filter(
      (notification) => !suppressedIds.has(notification.id) && (!target || !notificationMatchesDisplayedTalk(notification, target))
    );
  }

  function syncDisplayedTalkNotificationSuppression(notifications: NotificationItem[], target: DisplayedTalkTarget | null) {
    const currentNotificationIds = new Set(notifications.map((notification) => notification.id));
    if (locallySuppressedNotificationIds.some((notificationId) => !currentNotificationIds.has(notificationId))) {
      locallySuppressedNotificationIds = locallySuppressedNotificationIds.filter((notificationId) => currentNotificationIds.has(notificationId));
    }

    if (!target) {
      return;
    }

    const newlySuppressedIds = notifications
      .filter((notification) => notificationMatchesDisplayedTalk(notification, target))
      .map((notification) => notification.id)
      .filter((notificationId) => !locallySuppressedNotificationIds.includes(notificationId));

    if (!newlySuppressedIds.length) {
      return;
    }

    locallySuppressedNotificationIds = [...locallySuppressedNotificationIds, ...newlySuppressedIds];
    if (notificationToast && newlySuppressedIds.includes(notificationToast.id)) {
      notificationToast = null;
      window.clearTimeout(notificationToastTimer);
    }
    void handleContentOpen(target.appId, target.contentId, { ignoreSuppression: true, skipRemember: true }).then((accepted) => {
      if (accepted) {
        return;
      }

      locallySuppressedNotificationIds = locallySuppressedNotificationIds.filter(
        (notificationId) => !newlySuppressedIds.includes(notificationId)
      );
    });
  }

  function visibleOtherTalkMessageIds(talkId: string) {
    const thread = deviceState.messages.find((item) => item.id === talkId) ?? deviceState.chatThreads.find((item) => item.id === talkId);
    if (!thread) {
      return [];
    }

    return thread.messages.filter((message) => message.sender === "other").map((message) => message.id);
  }

  function localTalkReadCursorCanAdvance(talkId: string, messageId: string) {
    const messageIds = visibleOtherTalkMessageIds(talkId);
    const requestedIndex = messageIds.indexOf(messageId);
    if (requestedIndex < 0) {
      return false;
    }

    const currentCursor = uiState.localTalkReadCursors[talkId] ?? "";
    const currentIndex = currentCursor ? messageIds.indexOf(currentCursor) : -1;
    return requestedIndex >= currentIndex;
  }

  function appIdFromQuery(value: string | null): AppId | null {
    if (!value) {
      return null;
    }

    return isAppId(value) ? value : null;
  }

  function applyContentAvailability<T extends ScenarioContentMeta>(
    items: T[],
    state: PlayerState,
    corruptor: (item: T) => T
  ) {
    const contentStates = new Map(state.contentStates.map((item) => [item.contentId, item.state]));

    return items.flatMap((item) => {
      if (!item.contentId || !item.initialState || item.initialState === "normal") {
        return [item];
      }

      const currentState = contentStates.get(item.contentId);
      const repaired = currentState === "repaired" || currentState === "unlocked";

      if (item.initialState === "hidden") {
        return repaired ? [{ ...item, corrupted: false }] : [];
      }

      return [
        repaired
          ? { ...item, corrupted: false }
          : corruptor({ ...item, corrupted: true })
      ];
    });
  }

  function corruptPhoto(photo: PhotoItem): PhotoItem {
    return {
      ...photo
    };
  }

  function repairDisplayLabel(item: ScenarioContentMeta, fallback: string) {
    return item.repairLabel?.trim() || fallback;
  }

  function corruptNote(note: NoteItem): NoteItem {
    return {
      ...note,
      title: repairDisplayLabel(note, "□□□□□□"),
      body: "<ERROR コンテンツへのリンクが破損しています>"
    };
  }

  function corruptMail(mail: MailItem): MailItem {
    return {
      ...mail,
      from: "取得不能",
      to: "取得不能",
      cc: undefined,
      subject: repairDisplayLabel(mail, "破損したメール"),
      date: "----/--/-- --:--",
      body: "<ERROR コンテンツへのリンクが破損しています>"
    };
  }

  function corruptCalendarEvent(event: CalendarEvent): CalendarEvent {
    return {
      ...event,
      title: repairDisplayLabel(event, "破損した予定"),
      date: "--/--",
      time: "--:--",
      place: "取得不能",
      memo: "予定データが壊れています。"
    };
  }

  function corruptBrowserTab(tab: BrowserTabItem): BrowserTabItem {
    return {
      ...tab,
      title: repairDisplayLabel(tab, "破損したタブ"),
      url: undefined,
      allowedUrls: undefined
    };
  }

  function corruptRadioItem(item: RadioEpisodeItem): RadioEpisodeItem {
    return {
      ...item,
      programTitle: repairDisplayLabel(item, "□□□□□□ □□□□□"),
      audioUrl: undefined
    };
  }

  function corruptMessageThread(thread: MessageThread): MessageThread {
    return {
      ...thread,
      contactName: repairDisplayLabel(thread, "□□□□□□"),
      messages: [
        {
          id: `${thread.id}-corrupted`,
          sender: "other",
          body: "□□□□□□ □□□□□□",
          sentAt: "--:--"
        }
      ]
    };
  }

  function corruptChatThread(thread: ChatAppThread): ChatAppThread {
    return {
      ...thread,
      roomName: repairDisplayLabel(thread, "□□□□□□"),
      messages: [
        {
          id: `${thread.id}-corrupted`,
          sender: "other",
          senderName: "匿名",
          body: "□□□□□□ □□□□□□",
          sentAt: "--:--"
        }
      ]
    };
  }

  function photoAttachmentFromBody(body: string, photos: PhotoItem[]): MessageAttachment | undefined {
    const photoId = photoMessagePattern.exec(body.trim())?.[1];
    if (!photoId) {
      return undefined;
    }

    const photo = photos.find((item) => (
      (item.contentId ?? item.id) === photoId
      && (item.imageUrl || item.audioUrl || item.videoUrl)
      && !item.corrupted
    ));
    if (!photo?.imageUrl && !photo?.audioUrl && !photo?.videoUrl) {
      return undefined;
    }

    if (photo.mediaKind === "video" && photo.videoUrl) {
      return {
        kind: "video",
        ...(photo.attachmentId ? { attachmentId: photo.attachmentId } : {}),
        contentId: photo.contentId ?? photo.id,
        albumContentId: photo.contentId ?? photo.id,
        ...(photo.imageUrl ? { imageUrl: photo.imageUrl } : {}),
        videoUrl: photo.videoUrl
      };
    }

    if (photo.mediaKind === "still_video" && photo.audioUrl) {
      return {
        kind: "audio",
        ...(photo.attachmentId ? { attachmentId: photo.attachmentId } : {}),
        contentId: photo.contentId ?? photo.id,
        albumContentId: photo.contentId ?? photo.id,
        ...(photo.imageUrl ? { imageUrl: photo.imageUrl } : {}),
        audioUrl: photo.audioUrl
      };
    }

    return {
      kind: "image",
      ...(photo.attachmentId ? { attachmentId: photo.attachmentId } : {}),
      contentId: photo.contentId ?? photo.id,
      albumContentId: photo.contentId ?? photo.id,
      imageUrl: photo.imageUrl ?? ""
    };
  }

  function radioContentId(item: RadioEpisodeItem) {
    return item.contentId ?? item.id;
  }

  function shareAttachmentFromBody(body: string, radioItems: RadioEpisodeItem[]): MessageAttachment | undefined {
    const contentId = shareMessagePattern.exec(body.trim())?.[1];
    if (!contentId) {
      return undefined;
    }

    const radioItem = radioItems.find((item) => radioContentId(item) === contentId && !item.corrupted);
    if (!radioItem) {
      return undefined;
    }

    return {
      kind: "share",
      appId: "radio",
      contentId: radioContentId(radioItem),
      title: radioItem.programTitle
    };
  }

  function talkMessageBody(body: string, attachment: MessageAttachment | undefined) {
    const normalized = body.trim();
    return attachment && (photoMessagePattern.test(normalized) || shareMessagePattern.test(normalized)) ? "" : body;
  }

  function mergeSmsMessages(
    baseThreads: MessageThread[],
    state: PlayerState,
    photos: PhotoItem[],
    radioItems: RadioEpisodeItem[],
    pendingMessages: PendingTalkMessage[],
    temporaryMessages: GameOverTalkMessage[]
  ) {
    const contentStates = new Map(state.contentStates.map((item) => [item.contentId, item.state]));
    const unlockedAttachments = new Map((state.unlockedAttachments ?? []).map((item) => [item.contentId, item]));
    const threads = baseThreads.map((thread) => ({
      ...thread,
      messages: thread.messages.map((message) => applyAttachmentState(
        { ...message, sentAt: talkMessageDisplayTime(message) },
        contentStates,
        unlockedAttachments
      ))
    }));

    const smsMessages = [
      ...state.smsMessages,
      ...pendingMessages.filter((message) => message.kind === "sms"),
      ...temporaryMessages.filter((message) => message.kind === "sms")
    ];

    for (const smsMessage of smsMessages) {
      let thread = threads.find((item) => item.id === smsMessage.talkId);

      if (!thread) {
        continue;
      }

      if (thread.messages.some((message) => message.id === smsMessage.id)) {
        continue;
      }

      const generatedAttachment = photoAttachmentFromBody(smsMessage.body, photos) ?? shareAttachmentFromBody(smsMessage.body, radioItems);
      const attachment = generatedAttachment ?? smsMessage.attachment ?? undefined;
      const message: Message = {
        seq: smsMessage.seq,
        id: smsMessage.id,
        sender: smsMessage.sender === "other" ? "other" : "owner",
        body: talkMessageBody(smsMessage.body, attachment),
        ...(smsMessage.avatarUrl ? { avatarUrl: smsMessage.avatarUrl } : {}),
        ...(smsMessage.segments ? { segments: smsMessage.segments } : {}),
        ...("quickReplies" in smsMessage && Array.isArray(smsMessage.quickReplies) && smsMessage.quickReplies.length
          ? { quickReplies: smsMessage.quickReplies }
          : {}),
        sentAt: talkMessageDisplayTime(smsMessage),
        ...(typeof smsMessage.delayMs === "number" ? { delayMs: smsMessage.delayMs } : {}),
        ...(smsMessage.delayOnFirstDisplay ? { delayOnFirstDisplay: true } : {}),
        ...(smsMessage.historyRepairId ? { historyRepairId: smsMessage.historyRepairId } : {}),
        attachment
      };
      thread.messages.push(applyAttachmentState(message, contentStates, unlockedAttachments));
    }

    return threads;
  }

  function applyAttachmentState<T extends Message>(
    message: T,
    contentStates: Map<string, string>,
    unlockedAttachments: Map<string, PlayerState["unlockedAttachments"][number]>
  ): T {
    if (!message.attachment) {
      return message;
    }

    if (!isLockedAttachment(message.attachment)) {
      return message;
    }

    const locked = contentStates.get(message.attachment.contentId) !== "unlocked";
    const unlocked = unlockedAttachments.get(message.attachment.contentId);
    const attachment: MessageAttachment = {
      ...message.attachment,
      locked,
      ...(locked || !unlocked
        ? {}
        : {
            unlockedTitle: unlocked.title,
            unlockedBody: unlocked.body,
            ...(unlocked.media ? { unlockedMedia: unlocked.media } : {})
          })
    };

    return { ...message, attachment };
  }

  function isLockedAttachment(attachment: MessageAttachment): attachment is LockedAttachment {
    return attachment.kind === "locked";
  }

  function mergeChatMessages(
    baseThreads: ChatAppThread[],
    state: PlayerState,
    photos: PhotoItem[],
    radioItems: RadioEpisodeItem[],
    pendingMessages: PendingTalkMessage[],
    temporaryMessages: GameOverTalkMessage[]
  ) {
    const contentStates = new Map(state.contentStates.map(item => [item.contentId, item.state]));
    const unlockedAttachments = new Map(state.unlockedAttachments.map(item => [item.contentId, item]));
    const threads = baseThreads.map((thread) => ({
      ...thread,
      messages: thread.messages.map((message) => applyAttachmentState({ ...message, sentAt: talkMessageDisplayTime(message) }, contentStates, unlockedAttachments))
    }));

    const chatMessages = [
      ...state.chatMessages,
      ...pendingMessages.filter((message) => message.kind === "chat"),
      ...temporaryMessages.filter((message) => message.kind === "chat")
    ];

    for (const chatMessage of chatMessages) {
      let thread = threads.find((item) => item.id === chatMessage.talkId);

      if (!thread) {
        continue;
      }

      if (thread.messages.some((message) => message.id === chatMessage.id)) {
        continue;
      }

      const generatedAttachment = photoAttachmentFromBody(chatMessage.body, photos) ?? shareAttachmentFromBody(chatMessage.body, radioItems);
      const attachment = generatedAttachment ?? chatMessage.attachment ?? undefined;
      const message: ChatAppMessage = {
        seq: chatMessage.seq,
        id: chatMessage.id,
        sender: chatMessage.sender,
        senderName: chatMessage.senderName ?? (chatMessage.sender === "owner" ? "あなた" : "匿名"),
        body: talkMessageBody(chatMessage.body, attachment),
        ...(chatMessage.avatarUrl ? { avatarUrl: chatMessage.avatarUrl } : {}),
        ...(chatMessage.segments ? { segments: chatMessage.segments } : {}),
        ...("quickReplies" in chatMessage && Array.isArray(chatMessage.quickReplies) && chatMessage.quickReplies.length
          ? { quickReplies: chatMessage.quickReplies }
          : {}),
        sentAt: talkMessageDisplayTime(chatMessage),
        ...(typeof chatMessage.delayMs === "number" ? { delayMs: chatMessage.delayMs } : {}),
        ...(chatMessage.delayOnFirstDisplay ? { delayOnFirstDisplay: true } : {}),
        ...(chatMessage.historyRepairId ? { historyRepairId: chatMessage.historyRepairId } : {}),
        attachment
      };
      thread.messages.push(applyAttachmentState(message, contentStates, unlockedAttachments));
    }

    return threads;
  }

  function persist(partial: Partial<PersistedUiState>) {
    uiState = { ...uiState, ...partial };
    saveCurrentUiState();
  }

  function saveCurrentUiState() {
    saveUiState(playerMode !== "server" ? { ...uiState, sessionToken: undefined } : uiState);
  }

  function currentPhoneRoute(): PhoneHistoryRoute {
    if (!activeAppId) return { kind: "home" };
    // focusは外部からの表示要求。アプリ内で選択した後は実際の表示通知を優先する。
    const displayed = displayedContent?.appId === activeAppId ? displayedContent : displayedTalkTarget;
    return appRoute(activeAppId, displayed?.appId === activeAppId ? displayed.contentId : focusedContentId);
  }

  function isListDetailApp(appId: AppId) {
    return LIST_START_APP_IDS.includes(appId) || DETAIL_START_APP_IDS.includes(appId);
  }

  function browserTabFor(contentId: string) {
    return deviceState.browserTabs.find((tab) => browserTabContentId(tab) === contentId);
  }

  // 履歴の段には、その画面を復元できる情報を記録する。ブラウザーはタブ内のページ履歴も含める。
  function appRoute(appId: AppId, contentId = ""): PhoneHistoryRoute {
    if (!contentId) {
      return { kind: "app", appId };
    }
    const tab = appId === "browser" ? browserTabFor(contentId) : undefined;
    const page = appId === "browser" ? browserPages[contentId] ?? (tab && initialBrowserPage(tab)) : undefined;
    return { kind: "app", appId, contentId, ...(page ? { page } : {}) };
  }

  function setBrowserPage(contentId: string, page: BrowserPageHistory) {
    browserPages = { ...browserPages, [contentId]: page };
  }

  function currentHistoryRoute() {
    return currentPhoneHistoryState(window.history, phoneHistoryScope)?.route ?? null;
  }

  function initializePhoneHistory() {
    if (qaMode) {
      return;
    }
    window.history.scrollRestoration = "manual";
    phoneHistoryReady = true;
    replacePhoneHistoryRoute(window.history, phoneHistoryScope, currentPhoneRoute());
  }

  function resetPhoneHistoryBoundary(route: PhoneHistoryRoute = { kind: "home" }) {
    phoneHistoryNavigationId += 1;
    cancelPhoneHistoryViewRestore();
    searchAgentScrollPosition = undefined;
    if (!phoneHistoryReady || qaMode) {
      return;
    }
    phoneHistoryScope = crypto.randomUUID();
    replacePhoneHistoryRoute(window.history, phoneHistoryScope, route);
  }

  function pushCurrentPhoneRoute(route: PhoneHistoryRoute, preserveView = false) {
    phoneHistoryNavigationId += 1;
    if (!phoneHistoryReady || qaMode) {
      return;
    }
    saveCurrentPhoneHistoryView();
    const view = preserveView ? currentPhoneHistoryState(window.history, phoneHistoryScope)?.view : undefined;
    cancelPhoneHistoryViewRestore();
    pushPhoneHistoryRoute(window.history, phoneHistoryScope, route, view);
    searchAgentScrollPosition = undefined;
  }

  function replaceCurrentPhoneRoute(route: PhoneHistoryRoute) {
    if (!phoneHistoryReady || qaMode) {
      return;
    }
    replacePhoneHistoryRoute(window.history, phoneHistoryScope, route);
  }

  // 表示が操作以外で変わった時だけ、現在の段を表示に合わせる。開封通信の応答では履歴を書かない。
  function syncPhoneHistoryContent(appId: AppId, contentId: string) {
    const current = currentHistoryRoute();
    if (current?.kind !== "app" || current.appId !== appId) {
      return;
    }
    const next = { ...appRoute(appId, contentId), ...(current.searchAgentOpen ? { searchAgentOpen: true } : {}) };
    if (!samePhoneHistoryRoute(current, next)) {
      replaceCurrentPhoneRoute(next);
    }
  }

  function requestSearchAgentClose(options: { recordHistory?: boolean } = {}) {
    if (options.recordHistory) {
      const current = currentHistoryRoute();
      const route = currentPhoneRoute();
      // 着信で同じ画面のまま閉じる時も、利用者による閉じと同じ一段の戻る操作にする。
      if (current?.searchAgentOpen && samePhoneHistoryPage(current, route)) {
        pushCurrentPhoneRoute(route, true);
      }
    }
    searchAgentCloseRequestId += 1;
    searchAgentOpen = false;
    searchAgentRestoreRequest = null;
  }

  function handleSearchAgentOpenChange(open: boolean, source: "user" | "system" = "user") {
    const changed = searchAgentOpen !== open;
    // modal等による閉じでも同じ画面の位置を保存し、境界変更後の旧通知は取り込まない。
    if (changed && !open && source === "system" && searchAgentScrollPosition) {
      const current = currentHistoryRoute();
      if (current && samePhoneHistoryPage(current, currentPhoneRoute())) saveCurrentPhoneHistoryView();
    }
    searchAgentOpen = open;
    if (source === "user" || open || !phoneHistoryViewRestoring) searchAgentRestoreRequest = null;
    if (!changed || source !== "user") return;
    const route = currentPhoneRoute();
    const current = currentHistoryRoute();
    const samePage = current !== null && samePhoneHistoryPage(current, route);
    const { searchAgentOpen: _previousOpen, ...page } = route;
    pushCurrentPhoneRoute({ ...page, ...(open ? { searchAgentOpen: true } : {}) }, samePage);
    if (!samePage) saveCurrentPhoneHistoryView();
  }

  function captureCurrentPhoneHistoryView(): PhoneHistoryView | undefined {
    if (!phoneHistoryReady || qaMode || phoneHistoryViewRestoring || !phoneHistorySurface
      || !phoneHistorySurface.isConnected) return;
    return {
      appScroll: capturePhoneHistoryScroll(phoneHistorySurface),
      ...(searchAgentScrollPosition ? { searchAgent: searchAgentScrollPosition } : {})
    };
  }

  function handleSearchAgentScrollChange(position: NonNullable<PhoneHistoryView["searchAgent"]>) {
    if (!phoneHistoryReady || qaMode || phoneHistoryViewRestoring || !searchAgentOpen) return;
    // パネル自身の通知は定数時間で保持し、履歴への保存は離脱時だけ行う。
    searchAgentScrollPosition = position;
  }

  function saveCurrentPhoneHistoryView() {
    const view = captureCurrentPhoneHistoryView();
    if (!view) return;
    const state = currentPhoneHistoryState(window.history, phoneHistoryScope);
    if (!state) return;
    replacePhoneHistoryView(window.history, phoneHistoryScope, { ...state.view, ...view });
  }

  function cancelPhoneHistoryViewRestore() {
    phoneHistoryScrollCleanup?.();
    phoneHistoryScrollCleanup = undefined;
    phoneHistoryViewRestoring = false;
  }

  async function restorePhoneHistoryView(state: PhoneHistoryState, navigationId: number, closeRequestId: number) {
    await tick();
    if (navigationId !== phoneHistoryNavigationId) return;
    if (!samePhoneHistoryPage(state.route, currentPhoneRoute())) {
      phoneHistoryViewRestoring = false;
      return;
    }
    phoneHistoryScrollCleanup = restorePhoneHistoryScroll(phoneHistorySurface, state.view?.appScroll ?? []);
    // 各アプリの初期表示に伴うスクロールが終わってから、保存位置を確定する。
    await new Promise<void>((resolve) => window.requestAnimationFrame(() => resolve()));
    if (navigationId !== phoneHistoryNavigationId) return;
    phoneHistoryScrollCleanup?.();
    phoneHistoryScrollCleanup = restorePhoneHistoryScroll(phoneHistorySurface, state.view?.appScroll ?? []);
    searchAgentRestoreRequest = {
      id: ++searchAgentRestoreRequestId,
      open: closeRequestId === searchAgentCloseRequestId && Boolean(state.route.searchAgentOpen),
      ...state.view?.searchAgent
    };
    await tick();
    if (navigationId === phoneHistoryNavigationId) phoneHistoryViewRestoring = false;
  }

  function captureContentNavigation() {
    // 新しいopen同士は最後に選んだ要求を優先する。背景開封やパネル表示には干渉しない。
    const requestId = ++contentNavigationRequestId;
    const closeRequestId = searchAgentCloseRequestId;
    const historyScope = phoneHistoryScope;
    const sessionToken = uiState.sessionToken;
    return () => requestId === contentNavigationRequestId
      && closeRequestId === searchAgentCloseRequestId
      && historyScope === phoneHistoryScope
      && sessionToken === uiState.sessionToken
      && !uiState.locked
      && !globalErrorVisible;
  }

  function clearPhoneRoute(closeSearchAgent = true) {
    if (closeSearchAgent) requestSearchAgentClose();
    activeAppId = null;
    focusedContentId = "";
    focusedTalkHistoryRepairId = "";
    shadeOpen = false;
    inFlightContentOpenKeys = [];
    inFlightMediaObservedKeys = [];
    suppressedContentOpenKeys = [];
    transientAssistantMessage = undefined;
    temporaryTalkBackLink = null;
  }

  function handlePhoneHistoryPop(event: PopStateEvent) {
    let state = phoneHistoryStateFrom(event.state);
    if (qaMode) return;
    if (state?.scope === phoneHistoryScope) {
      savePhoneHistoryViewBeforePop(window.history, phoneHistoryScope, currentPhoneRoute(), captureCurrentPhoneHistoryView);
    }
    // 端末以外の段に着いた時も、着いた段を正として巻戻し待ちを終える。
    if (consumePhoneHistoryPop(window.history, event.state)) return;
    // 新しいページには古いmemory履歴の中身がない。他サイトの履歴には触れない。
    if (!state && !(isMemoryStorage && phoneHistoryMarkerFrom(event.state))) return;
    searchAgentScrollPosition = undefined;
    if (state && state.scope === phoneHistoryScope) state = currentPhoneHistoryState(window.history, phoneHistoryScope) ?? state;

    if (!state || state.scope !== phoneHistoryScope || uiState.locked || !uiState.sessionToken || outOfGameVisible || gameOverVisible || allClearVisible || activeIncomingCall) {
      phoneHistoryNavigationId += 1;
      cancelPhoneHistoryViewRestore();
      clearPhoneRoute();
      replaceCurrentPhoneRoute({ kind: "home" });
      return;
    }

    const samePage = samePhoneHistoryPage(state.route, currentPhoneRoute());
    cancelPhoneHistoryViewRestore();
    phoneHistoryViewRestoring = true;
    requestSearchAgentClose();
    const closeRequestId = searchAgentCloseRequestId;
    const navigationId = ++phoneHistoryNavigationId;
    const targetState = state;
    const restored = samePage ? Promise.resolve() : restorePhoneHistoryRoute(targetState.route, navigationId);
    void restored.then(() => restorePhoneHistoryView(targetState, navigationId, closeRequestId));
  }

  async function restorePhoneHistoryRoute(route: PhoneHistoryRoute, navigationId: number) {
    if (!uiState.sessionToken) {
      return;
    }
    const sessionToken = uiState.sessionToken;

    if (route.kind === "home") {
      if (!await refreshPlayerStateWithRetry(sessionToken, "AP-STATE") || navigationId !== phoneHistoryNavigationId) {
        return;
      }
      clearPhoneRoute(false);
      return;
    }

    if (!route.contentId) {
      // 一覧は手元の状態で表示でき、戻る操作のたびに通信を待たせない。
      if (!isListDetailApp(route.appId)
        && (!await refreshPlayerStateWithRetry(sessionToken, "AP-STATE") || navigationId !== phoneHistoryNavigationId)) {
        return;
      }
      const app = apps.find((item) => item.id === route.appId && item.available);
      if (!app) {
        fallbackPhoneHistoryToHome();
        return;
      }
      focusAppContent(route.appId, "", false);
      return;
    }

    // 同じタブ内のページ移動は項目を開き直さない。
    if (
      route.appId === "browser"
      && route.page
      && activeAppId === "browser"
      && displayedContent?.appId === "browser"
      && displayedContent.contentId === route.contentId
    ) {
      setBrowserPage(route.contentId, route.page);
      return;
    }

    const opened = await openPhoneHistoryContent(route.appId, route.contentId, navigationId);
    if (navigationId !== phoneHistoryNavigationId) {
      return;
    }
    if (!opened && !globalErrorVisible) {
      fallbackPhoneHistoryToApp(route.appId);
      return;
    }
    if (!opened) {
      return;
    }
    if (route.page) {
      setBrowserPage(route.contentId, route.page);
    }
    focusOpenedContent(route.appId, route.contentId, false);
  }

  async function openPhoneHistoryContent(appId: AppId, contentId: string, navigationId: number) {
    for (let attempt = 0; ; attempt += 1) {
      if (navigationId !== phoneHistoryNavigationId) return false;
      while (inFlightContentOpenKeys.includes(contentOpenKey(appId, contentId))) {
        if (navigationId !== phoneHistoryNavigationId) {
          return false;
        }
        await waitMs(50);
      }

      // 待機中に次の操作が始まった場合は、取り消した項目のhookを新たに実行しない。
      if (navigationId !== phoneHistoryNavigationId) return false;

      try {
        return await handleContentOpen(appId, contentId, {
          ignoreSuppression: true,
          skipRemember: true,
          throwOnRetryableError: true
        });
      } catch (error) {
        if (navigationId !== phoneHistoryNavigationId) {
          return false;
        }
        if (attempt >= PROGRESSION_RETRY_DELAYS_MS.length) {
          showGlobalError(error, { supportCode: "AP-STATE" });
          return false;
        }
      }
      await waitMs(PROGRESSION_RETRY_DELAYS_MS[attempt]);
    }
  }

  function fallbackPhoneHistoryToHome() {
    clearPhoneRoute(false);
    replaceCurrentPhoneRoute({ kind: "home" });
  }

  // 後から開けなくなった項目の段へ戻った時は、アプリが使えればその一覧へ移る。
  function fallbackPhoneHistoryToApp(appId: AppId) {
    if (!isListDetailApp(appId) || !apps.some((item) => item.id === appId && item.available)) {
      fallbackPhoneHistoryToHome();
      return;
    }
    focusAppContent(appId, "", false);
    replaceCurrentPhoneRoute(appRoute(appId));
  }

  function rememberAppContent(appId: AppId, contentId: string) {
    if (!contentId || uiState.lastContentByAppId[appId] === contentId) {
      return;
    }

    persist({
      lastContentByAppId: {
        ...uiState.lastContentByAppId,
        [appId]: contentId
      }
    });
  }

  function contentOpenKey(appId: AppId, contentId: string) {
    return `${appId}:${contentId}`;
  }

  function mediaObservedKey(appId: AppId, contentId: string) {
    return `media:${appId}:${contentId}`;
  }

  function pendingTalkReadCursorPayload(): TalkReadCursorPayload[] {
    const messages = [
      ...deviceState.messages.flatMap((thread) => thread.messages.map((message) => ({ ...message, talkId: thread.id }))),
      ...deviceState.chatThreads.flatMap((thread) => thread.messages.map((message) => ({ ...message, talkId: thread.id })))
    ];
    return Object.entries(uiState.pendingTalkReadCursors).flatMap(([talkId, messageId]) => {
      const message = messages.find((item) => item.talkId === talkId && item.id === messageId && item.sender === "other");
      return message ? [{ talkId, messageId }] : [];
    });
  }

  function clearSyncedTalkReadCursors(cursors: TalkReadCursorPayload[]) {
    if (!cursors.length) {
      return;
    }

    let changed = false;
    const nextPending = { ...uiState.pendingTalkReadCursors };
    for (const cursor of cursors) {
      if (nextPending[cursor.talkId] !== cursor.messageId) {
        continue;
      }
      delete nextPending[cursor.talkId];
      changed = true;
    }

    if (changed) {
      persist({ pendingTalkReadCursors: nextPending });
    }
  }

  function suppressNextContentOpenReport(appId: AppId, contentId: string) {
    const key = contentOpenKey(appId, contentId);
    if (!suppressedContentOpenKeys.includes(key)) {
      suppressedContentOpenKeys = [...suppressedContentOpenKeys, key];
    }
  }

  function focusAppContent(appId: AppId, contentId: string, addHistory = true) {
    // 復元はpopの開始時に閉じ済み。完了時に後続の明示遷移を取り消さない。
    if (addHistory) requestSearchAgentClose();
    shadeOpen = false;
    focusedContentId = contentId;
    focusedTalkHistoryRepairId = "";
    focusedContentRequestId += 1;
    transientAssistantMessage = undefined;
    suppressedContentOpenKeys = [];
    activeAppId = appId;
    trackEvent({ name: "app_open", appId });
    if (addHistory) {
      pushCurrentPhoneRoute(appRoute(appId, contentId));
    }
  }

  // Appが開封済みの項目を表示する。表示側の報告を1回だけ省く。
  // 外からの操作(addHistory)でブラウザーのタブを開いた時は、そのタブの最初のページへ移る。
  // 履歴の復元では、呼び出し側が当時のページ履歴を設定済み。
  function focusOpenedContent(appId: AppId, contentId: string, addHistory = true) {
    const tab = appId === "browser" && addHistory ? browserTabFor(contentId) : undefined;
    const startPage = tab && browserPageAtStart(browserPages[contentId], tab);
    if (startPage) {
      setBrowserPage(contentId, startPage);
    }
    focusAppContent(appId, contentId, addHistory);
    suppressNextContentOpenReport(appId, contentId);
  }

  // 一覧詳細アプリ内の操作(一覧から詳細、詳細から一覧)を履歴に積む。
  // 先行する外からの遷移や履歴の復元より、利用者の最後の操作を優先する。
  function handleAppNavigate(appId: AppId, contentId: string) {
    if (activeAppId !== appId) {
      return;
    }
    contentNavigationRequestId += 1;
    suppressedContentOpenKeys = [];
    pushCurrentPhoneRoute(appRoute(appId, contentId));
  }

  function handleDisplayedContentChange(appId: AppId, contentId: string) {
    displayedContent = { appId, contentId };
    if (activeAppId === appId) {
      syncPhoneHistoryContent(appId, contentId);
    }
  }

  // タブ内のページ移動。リンクとアプリ内の戻るボタンは履歴に積み、読み込み結果の補正は置き換える。
  function handleBrowserPageNavigate(contentId: string, page: BrowserPageHistory, mode: "push" | "replace") {
    setBrowserPage(contentId, page);
    if (activeAppId !== "browser") {
      return;
    }
    if (mode === "push") {
      contentNavigationRequestId += 1;
      pushCurrentPhoneRoute(appRoute("browser", contentId));
      return;
    }
    const current = currentHistoryRoute();
    if (current?.kind === "app" && current.appId === "browser" && current.contentId === contentId) {
      replaceCurrentPhoneRoute({ ...appRoute("browser", contentId), ...(current.searchAgentOpen ? { searchAgentOpen: true } : {}) });
    }
  }

  // 破損項目は開かず、ノイズと案内だけを出す。全アプリ共通。
  function handleBlockedContentTap(appId: AppId, contentId: string) {
    triggerNoise();
    recordBlockedContentLink(appId, contentId);
  }

  function showTalkBackLink(sourceAppId: TalkBackLinkAppId | null, targetAppId: AppId) {
    if (!sourceAppId || sourceAppId === targetAppId) {
      return;
    }

    temporaryTalkBackLink = {
      sourceAppId,
      targetAppId
    };
  }

  function openTalkBackLink() {
    const link = temporaryTalkBackLink;
    if (!link) {
      return;
    }

    temporaryTalkBackLink = null;
    notificationToast = null;
    appModalOpen = false;
    const app = apps.find((item) => item.id === link.sourceAppId);
    if (app) {
      saveCurrentPhoneHistoryView();
      if (!goBackInPhoneHistory(window.history, phoneHistoryScope, link.sourceAppId)) openApp(app);
    }
  }

  function clearLocalPlayerStateForReset() {
    clearPlayerStateCache();
    if (playerMode === "server") clearTranscriptStorage();
    clearTalkDelaySeenMessagesForMemoryKey(localPlayerMemoryKey(playerMode, uiState.sessionToken));
    clearStartConfirmationForReset();
    clearRuntimeState();
    playerState = null;
    persist({
      locked: initialDeviceLocked,
      sessionToken: undefined,
      lastContentByAppId: {},
      localTalkReadCursors: {},
      pendingTalkReadCursors: {}
    });
  }

  function clearLocalAuthenticationForLogout() {
    if (qaMode) {
      return;
    }

    clearPlayerStateCache();
    if (playerMode === "server") clearTranscriptStorage();
    clearTalkDelaySeenMessagesForMemoryKey(localPlayerMemoryKey(playerMode, uiState.sessionToken));
    clearRuntimeState();
    playerState = null;
    if (playerMode !== "server" && deviceLockMethod === "none") {
      clearStartConfirmationForReset();
    }
    persist({
      locked: initialDeviceLocked,
      sessionToken: undefined
    });
  }

  function clearStartConfirmationForReset() {
    if (qaMode) {
      return;
    }

    clearStartConfirmation();
    startConfirmationDone = false;
  }

  function shouldResetPlayerStateFromUrl() {
    return resetForTestingEnabled && isAppEntryPath(window.location.pathname, RESET_FOR_TESTING_PATH_SUFFIX);
  }

  function clearResetPlayerStateUrl() {
    if (shouldResetPlayerStateFromUrl()) {
      window.history.replaceState(window.history.state, "", appReturnUrl(window.location.pathname));
    }
  }

  function shouldLogoutFromUrl() {
    // browserの保存消去は、保存を読み込めない場合も使えるようmainで処理する。
    return playerMode === "server" && isAppEntryPath(window.location.pathname, LOGOUT_PATH_SUFFIX);
  }

  function clearLogoutUrl() {
    if (shouldLogoutFromUrl()) {
      window.history.replaceState(window.history.state, "", appReturnUrl(window.location.pathname));
    }
  }

  function clearRuntimeState() {
    stopRadioPlayback();
    cancelPresentations();
    activeAppId = null;
    shadeOpen = false;
    pendingNotificationOpen = null;
    incomingCall = undefined;
    locallyCompletedIncomingCallIds = [];
    focusedContentId = "";
    focusedTalkHistoryRepairId = "";
    inFlightContentOpenKeys = [];
    inFlightMediaObservedKeys = [];
    suppressedContentOpenKeys = [];
    transientAssistantMessage = undefined;
    appModalOpen = false;
    displayedTalkTarget = null;
    displayedContent = null;
    browserPages = {};
    temporaryTalkBackLink = null;
    locallySuppressedNotificationIds = [];
    notificationToast = null;
    seenNotificationIds = [];
    notificationTrackingInitialized = false;
    temporaryTalkMessages = [];
    pendingTalkMessages = [];
    replyDelayAnchorsByThread = {};
    gameOverVisible = false;
    gameOverReturning = false;
    gameOverTalk = null;
    gameOverReasonMessage = "";
    allClearVisible = false;
    allClearReturning = false;
    allClearTarget = null;
    allClearAutoplay = false;
    radioAutoplayContentId = "";
    radioAutoplayRequestId = 0;
    pendingShareDraft = null;
    pendingPlayerPasscode = "";
    accessCodeEntryError = "";
    window.clearTimeout(notificationToastTimer);
    window.clearTimeout(gameOverOverlayTimer);
    window.clearTimeout(allClearOverlayTimer);
    clearScenarioWakeTimer();
    resetPhoneHistoryBoundary();
  }

  function cancelPresentations() {
    presentationGeneration += 1;
    const resolveSequence = presentationSequenceResolve;
    presentationSequenceResolve = null;
    pendingPresentationSequenceCount = 0;
    pendingPresentationCount = 0;
    clearTransientPresentationEffects();
    window.clearTimeout(gameOverOverlayTimer);
    window.clearTimeout(allClearOverlayTimer);
    gameOverOverlayTimer = undefined;
    allClearOverlayTimer = undefined;
    temporaryTalkMessages = [];
    gameOverVisible = false;
    gameOverReturning = false;
    gameOverTalk = null;
    gameOverReasonMessage = "";
    allClearVisible = false;
    allClearReturning = false;
    allClearTarget = null;
    allClearAutoplay = false;
    resolveSequence?.();
    presentationQueue = Promise.resolve();
  }

  async function resetPlayerForTesting() {
    if (!uiState.sessionToken) {
      return false;
    }

    playerOperationGeneration += 1;
    try {
      const result = await resetPlayerState(uiState.sessionToken);
      if (result.ok) {
        return true;
      }

      applyErrorPlayerState(result);
    } catch {
      return false;
    }

    return false;
  }

  async function resetPlayerStateFromUrl() {
    if (await resetPlayerForTesting()) {
      clearLocalPlayerStateForReset();
      clearResetPlayerStateUrl();
      window.location.replace(appReturnUrl(window.location.pathname));
    } else {
      showGlobalError("reset_for_testing_failed", {supportCode:"AP-RESET"});
    }
  }

  async function logoutPlayerFromUrl() {
    playerOperationGeneration += 1;
    try {
      clearTranscriptStorage();
      clearLocalAuthenticationForLogout();
      clearLogoutUrl();
      trackEvent({ name: "logout", source: "url_suffix" });
    } catch (error) {
      if (!isBrowserPlayerStorageError(error)) {
        showGlobalError(error, { supportCode: "AP-STATE" });
      }
    }
  }

  async function confirmStart() {
    if (playerMode !== "server" && !browserAccessCodeRequired && deviceLockMethod === "none" && !uiState.sessionToken) {
      const opened = await openBrowserSession();
      if (!opened.ok) return opened;
    }
    saveStartConfirmation();
    startConfirmationDone = true;
    if (uiState.sessionToken && !uiState.locked) {
      void refreshPlayerStateWithRetry(uiState.sessionToken, "AP-STATE");
    }
    return { ok: true };
  }

  async function refreshPlayerState(sessionToken: string, acceptResult: () => boolean = () => true) {
    lastPlayerStateRefreshRequestedAt = Date.now();
    const result = await loadPlayerState(sessionToken);
    if (!result.ok && requiresPlayerEntry(result)) {
      applyErrorPlayerState(result);
      return;
    }
    if (!acceptResult()) return;

    if (result.ok) {
      applyPlayerState(result.playerState);
      return;
    }

    if (showBrowserProgressSizeError(result)) {
      return;
    }

    throw new Error(`player_state_refresh_failed:${result.error}`);
  }

  async function refreshPlayerStateWithRetry(
    sessionToken: string,
    supportCode: "AP-EVENT" | "AP-STATE",
    acceptResult: () => boolean = () => true
  ) {
    for (let attempt = 0; ; attempt += 1) {
      if (uiState.sessionToken !== sessionToken || uiState.locked || outOfGameVisible || !acceptResult()) {
        return false;
      }

      try {
        await refreshPlayerState(sessionToken, acceptResult);
        return acceptResult();
      } catch (error) {
        if (!acceptResult()) {
          return false;
        }
        if (attempt >= PROGRESSION_RETRY_DELAYS_MS.length) {
          showGlobalError(error, { supportCode });
          return false;
        }
      }

      await waitMs(PROGRESSION_RETRY_DELAYS_MS[attempt]);
    }
  }

  function clearScenarioWakeTimer() {
    scenarioWakeGeneration += 1;
    window.clearTimeout(scenarioWakeTimer);
    scenarioWakeTimer = undefined;
    scenarioWakeTimerKey = "";
  }

  function syncScenarioWakeTimer(wakeAt: string | null, sessionToken: string | undefined, locked: boolean, suspended: boolean) {
    if (qaMode || !wakeAt || !sessionToken || locked || suspended) {
      clearScenarioWakeTimer();
      return;
    }

    const wakeTime = Date.parse(wakeAt);
    if (!Number.isFinite(wakeTime)) {
      clearScenarioWakeTimer();
      return;
    }

    const key = `${sessionToken}:${wakeAt}`;
    if (scenarioWakeTimer !== undefined && scenarioWakeTimerKey === key) {
      return;
    }

    window.clearTimeout(scenarioWakeTimer);
    scenarioWakeGeneration += 1;
    const generation = scenarioWakeGeneration;
    scenarioWakeTimerKey = key;
    scenarioWakeTimer = window.setTimeout(() => {
      if (scenarioWakeGeneration !== generation || scenarioWakeTimerKey !== key) {
        return;
      }
      if (!uiState.sessionToken || uiState.locked || pendingPresentationSequenceCount > 0 || presentationSequenceResolve !== null || outOfGameVisible) {
        scenarioWakeTimer = undefined;
        return;
      }

      const sessionTokenAtWake = uiState.sessionToken;
      const acceptWakeResult = () =>
        scenarioWakeGeneration === generation &&
        scenarioWakeTimerKey === key &&
        uiState.sessionToken === sessionTokenAtWake &&
        !uiState.locked &&
        pendingPresentationSequenceCount === 0 &&
        presentationSequenceResolve === null &&
        !outOfGameVisible;
      void refreshPlayerStateWithRetry(sessionTokenAtWake, "AP-EVENT", acceptWakeResult).then(() => {
        if (scenarioWakeGeneration !== generation || scenarioWakeTimerKey !== key) {
          return;
        }
        scenarioWakeTimer = undefined;
        syncScenarioWakeTimer(
          playerState?.nextScenarioWakeAt ?? null,
          uiState.sessionToken,
          uiState.locked,
          outOfGameVisible || pendingPresentationSequenceCount > 0 || presentationSequenceResolve !== null
        );
      });
    }, Math.max(SCENARIO_WAKE_TIMER_MIN_MS, Math.min(wakeTime - Date.now(), SCENARIO_WAKE_TIMER_MAX_MS)));
  }

  function refreshPlayerStateOnHomeIfStale() {
    if (qaMode || !uiState.sessionToken || uiState.locked) {
      return;
    }

    const elapsedMs = Date.now() - lastPlayerStateRefreshRequestedAt;
    if (lastPlayerStateRefreshRequestedAt > 0 && elapsedMs < PLAYER_STATE_HOME_REFRESH_INTERVAL_MS) {
      return;
    }

    void refreshPlayerState(uiState.sessionToken).catch(() => undefined);
  }

  function applyStartedSession(
    result: StartedSession,
    options: { locked: boolean; resumedBrowserProgress?: boolean }
  ) {
    const sessionChanged = playerSessionChanged(
      playerMode,
      uiState.sessionToken,
      result.sessionToken,
      options.resumedBrowserProgress === true
    );
    if (sessionChanged) {
      playerOperationGeneration += 1;
      clearTalkDelaySeenMessagesForMemoryKey(localPlayerMemoryKey(playerMode, uiState.sessionToken));
    }
    persist({
      locked: options.locked,
      sessionToken: result.sessionToken,
      ...(sessionChanged
        ? {
            lastContentByAppId: {},
            localTalkReadCursors: {},
            pendingTalkReadCursors: {}
          }
        : {})
    });
    if (sessionChanged) {
      displayedTalkTarget = null;
      browserPages = {};
      locallySuppressedNotificationIds = [];
    }
    applyPlayerState(result.playerState, { force: sessionChanged });
    enqueuePresentation(result.presentation);
    if (result.presentation?.sequence) return;
    if (!options.locked && pendingNotificationOpen) {
      const pendingOpen = pendingNotificationOpen;
      const pendingApp = apps.find((app) => app.id === pendingOpen.appId);
      pendingNotificationOpen = null;
      if (pendingApp) {
        openAppContent(pendingApp, pendingOpen.contentId);
      }
    }
  }

  function entryError(result: { error: string; status?: number }) {
    if (isBrowserProgressSizeFailure(result)) return result.error;
    if ((result.status === 400 && result.error === "invalid_access_code")
      || (result.status === 403 && result.error === "access_code_disabled")
      || (result.status === 503 && result.error === "access_code_secret_missing")) return result.error;
    if (result.error === "rate_limited" && result.status === 429) return result.error;
    return result.error === "invalid" && (result.status === 400 || result.status === 403 || result.status === undefined) ? result.error : "server_unavailable";
  }

  function entryFailure(result: { error: string; status?: number }) {
    const error = entryError(result);
    if (pendingPlayerPasscode && ["invalid_access_code", "access_code_disabled", "access_code_secret_missing", "rate_limited"].includes(error)) {
      pendingPlayerPasscode = "";
      accessCodeEntryError = error;
    }
    return { ok: false as const, error };
  }

  async function openBrowserSession(serialCode = pendingPlayerPasscode) {
    try {
      const existingBrowserMarker = loadBrowserPlayerMarker();
      const loaded = existingBrowserMarker ? await loadPlayerState(existingBrowserMarker) : null;
      const result = loaded?.ok
        ? { ...loaded, sessionToken: existingBrowserMarker ?? "" }
        : loaded && !requiresPlayerEntry(loaded)
          ? loaded
          : await startSession(serialCode);

      if (!result.ok) {
        applyErrorPlayerState(result);
        return entryFailure(result);
      }
      applyStartedSession(result, {
        locked: false,
        resumedBrowserProgress: Boolean(existingBrowserMarker && loaded?.ok)
      });
      pendingPlayerPasscode = "";
      accessCodeEntryError = "";
      trackEvent({ name: "unlock_device" });
      return { ok: true };
    } catch {
      return { ok: false, error: "server_unavailable" };
    }
  }

  async function startPlayerPasscodeSession(serialCode: string) {
    try {
      const result = await startSession(serialCode);
      if (!result.ok) {
        applyErrorPlayerState(result);
        return entryFailure(result);
      }
      applyStartedSession(result, { locked: false });
      trackEvent({ name: "unlock_device" });
      return { ok: true };
    } catch {
      return { ok: false, error: "server_unavailable" };
    }
  }

  async function authenticatePlayerPasscode(serialCode: string) {
    if (deviceLockMethod === "fixed-pin") {
      let verified: Awaited<ReturnType<typeof verifyAccessCode>>;
      try { verified = await verifyAccessCode(serialCode); }
      catch { return { ok: false, error: "server_unavailable" }; }
      if (!verified.ok) return entryFailure(verified);
      accessCodeEntryError = "";
      pendingPlayerPasscode = serialCode;
      if (!uiState.locked) persist({ locked: true });
      return { ok: true };
    }
    return playerMode === "browser" ? openBrowserSession(serialCode) : startPlayerPasscodeSession(serialCode);
  }

  async function unlockDevice(code: string) {
    if (localQaMode) {
      uiState = { ...uiState, locked: false };
      return { ok: true };
    }
    if (deviceLockMethod === "player-passcode") {
      return startPlayerPasscodeSession(code);
    }
    if (deviceLockMethod !== "fixed-pin") {
      return { ok: false, error: "not_available" };
    }

    try {
      const verified = await verifyDevicePin(code, uiState.sessionToken);
      if (!verified.ok) {
        return { ok: false, error: entryError(verified) };
      }
      if (verified.playerState) {
        applyPlayerState(verified.playerState);
        enqueuePresentation(verified.presentation);
      }
      if (playerMode !== "server") {
        return openBrowserSession();
      }
      if (!uiState.sessionToken && pendingPlayerPasscode) {
        const started = await startPlayerPasscodeSession(pendingPlayerPasscode);
        if (started.ok) pendingPlayerPasscode = "";
        return started;
      }
      if (!uiState.sessionToken) {
        return { ok: false, error: "server_unavailable" };
      }
      const loaded = await loadPlayerState(uiState.sessionToken);
      if (!loaded.ok) {
        applyErrorPlayerState(loaded);
        return { ok: false, error: entryError(loaded) };
      }
      applyStartedSession({ sessionToken: uiState.sessionToken, playerState: loaded.playerState }, { locked: false });
      trackEvent({ name: "unlock_device" });
      return { ok: true };
    } catch {
      return { ok: false, error: "server_unavailable" };
    }
  }

  function lockDevice() {
    const sourceAppId = activeAppId ?? undefined;
    clearRuntimeState();
    persist({ locked: true });
    trackEvent({ name: "lock_device", ...(sourceAppId ? { appId: sourceAppId } : {}) });
  }

  async function handleProtectionAction() {
    if (!resetForTestingEnabled) {
      lockDevice();
      return;
    }
    if (await resetPlayerForTesting()) {
      clearLocalPlayerStateForReset();
      window.location.replace(appReturnUrl(window.location.pathname));
      return;
    }
    showGlobalError("reset_for_testing_failed", { supportCode: "AP-RESET" });
  }

  function triggerNoise(durationMs = 100) {
    noiseVisible = true;
    window.clearTimeout(noiseTimer);
    noiseTimer = window.setTimeout(() => {
      noiseVisible = false;
    }, durationMs);
  }

  function clearTransientPresentationEffects() {
    noiseVisible = false;
    presentationEffectOverlay?.cancel();
    presentationEffectActive = false;
    window.clearTimeout(noiseTimer);
  }

  async function playPresentationEffect(effect: PresentationPayload["effects"][number], generation: number) {
    if (effect.type === "noise") {
      triggerNoise(effect.durationMs);
    } else {
      if (!presentationEffectOverlay) {
        throw new Error("全画面演出の表示領域を初期化できませんでした。");
      }
      await presentationEffectOverlay.play(effect);
    }
    if (effect.type !== "noise") return;
    await waitMs(effect.durationMs);
    if (generation !== presentationGeneration) return;
    noiseVisible = false;
    window.clearTimeout(noiseTimer);
  }

  function enqueuePresentation(
    presentation: PresentationPayload | undefined,
    options: { kind: TalkKind; talkId: string; previousState: PlayerState | null; nextState: PlayerState } | null = null
  ) {
    if (!presentation || (!presentation.effects.length && !presentation.sequence)) return;
    const generation = presentationGeneration;
    const hasSequence = presentation.sequence !== undefined;
    if (hasSequence) pendingPresentationSequenceCount += 1;
    // 作品Stageには、まだ再生を開始していない単発演出も占有中として見せる。
    pendingPresentationCount += 1;
    presentationQueue = presentationQueue.then(async () => {
      try {
        if (generation !== presentationGeneration || outOfGameVisible || activeIncomingCall) return;
        for (const effect of presentation.effects) {
          await playPresentationEffect(effect, generation);
          if (generation !== presentationGeneration) return;
        }
        const sequence = presentation.sequence;
        if (!sequence || generation !== presentationGeneration) return;
        await new Promise<void>((resolve, reject) => {
          presentationSequenceResolve = resolve;
          try {
            if (sequence.type === "game_over") {
              showGameOver(sequence.talk
                ? {
                    talkId: sequence.talk.talkId,
                    kind: sequence.talk.kind,
                    messages: sequence.talk.messages,
                    reasonMessage: sequence.reasonMessage
                  }
                : { kind: "generic", reasonMessage: sequence.reasonMessage }, options);
            } else {
              showAllClear({ target: sequence.target, autoplay: sequence.autoplay }, options);
            }
          } catch (error) {
            if (presentationSequenceResolve === resolve) {
              presentationSequenceResolve = null;
            }
            reject(error);
          }
        });
      } finally {
        if (hasSequence && generation === presentationGeneration) {
          pendingPresentationSequenceCount = Math.max(0, pendingPresentationSequenceCount - 1);
        }
      }
    }).catch((error) => showGlobalError(error, { supportCode: "AP-EFFECT" })).finally(() => {
      // 失敗時もエラー画面へ移ってから解除し、一瞬だけhomeを報告しない。
      if (generation === presentationGeneration) {
        pendingPresentationCount = Math.max(0, pendingPresentationCount - 1);
      }
    });
  }

  function stopBackgroundMediaPlayback() {
    stopAudioPlayback("incoming_call");
    radioPlaybackSerial += 1;
    radioPlayback = emptyRadioPlaybackState(radioPlaybackSerial);
    radioPlaybackLoadingItemId = "";
    window.dispatchEvent(new CustomEvent("xstoryphone:stop-audio-playback", { detail: { reason: "incoming_call" } }));

    for (const media of document.querySelectorAll<HTMLMediaElement>("audio, video")) {
      try {
        media.pause();
        media.currentTime = 0;
      } catch (error) {
        // 読み込み前や破棄中の media は停止や currentTime 変更に失敗することがある。
        console.warn("[media:stop]", error);
      }
    }
  }

  function handleIncomingCallEvent(event: Event) {
    const detail = (event as CustomEvent<IncomingCallItem>).detail;

    if (!detail?.id || !detail.name) {
      return;
    }

    if (locallyCompletedIncomingCallIds.includes(detail.id)) {
      return;
    }

    resetPhoneHistoryBoundary();
    incomingCall = detail;
    shadeOpen = false;
    noiseVisible = false;
    window.clearTimeout(noiseTimer);
  }

  function handleAudioPlaybackComplete(event: Event) {
    const detail = (event as CustomEvent<{ contentId?: string; attachmentId?: string }>).detail;
    recordAudioPlaybackComplete(detail);
  }

  function recordBackgroundScenarioEvent(
    sessionToken: string,
    eventId: string,
    payload: Record<string, unknown>,
    options: { stopWhenLocked?: boolean; returnRejection?: boolean } = {}
  ) {
    const generation = playerOperationGeneration;
    // 到達通知は再試行待ちも含めて順番に送る。演出・音声の完了までは待たない。
    const result = backgroundScenarioEventQueue.then(() => sendBackgroundScenarioEvent(
      sessionToken, eventId, payload, options, generation
    ));
    backgroundScenarioEventQueue = result.then(() => undefined, () => undefined);
    return result;
  }

  async function sendBackgroundScenarioEvent(
    sessionToken: string,
    eventId: string,
    payload: Record<string, unknown>,
    options: { stopWhenLocked?: boolean; returnRejection?: boolean },
    generation: number
  ) {
    // 致命的エラー画面へ移った後は、通信結果を適用せず再試行もしない。
    const shouldStop = () => globalErrorVisible
      || generation !== playerOperationGeneration
      || uiState.sessionToken !== sessionToken
      || (options.stopWhenLocked !== false && uiState.locked);

    for (let attempt = 0; ; attempt += 1) {
      if (shouldStop()) {
        return null;
      }

      try {
        const result = await recordScenarioEvent(sessionToken, eventId, payload);
        if (shouldStop()) {
          return null;
        }
        if (!result.ok && options.returnRejection && result.playerState && (
          result.status === 422 || (result.status === 409 && result.error === "incoming_call_active")
        )) {
          // 作者の拒否理由を認証・競合エラーと取り違えず、更新済み状態とともに返す。
          applyPlayerState(result.playerState);
          return result;
        }
        if (!result.ok && requiresPlayerEntry(result)) {
          applyErrorPlayerState(result);
          return result;
        }
        if (result.ok) {
          return result;
        }

        applyErrorPlayerState(result);
        const retryable = result.retryable === true || (result.status === 409 && result.error === "conflict");
        if (!retryable || attempt >= PROGRESSION_RETRY_DELAYS_MS.length) {
          showGlobalError(result.error, { supportCode: "AP-EVENT" });
          return result;
        }
      } catch (error) {
        if (shouldStop()) {
          return null;
        }
        if (attempt >= PROGRESSION_RETRY_DELAYS_MS.length) {
          showGlobalError(error, { supportCode: "AP-EVENT" });
          return null;
        }
      }

      if (shouldStop()) {
        return null;
      }
      await waitMs(PROGRESSION_RETRY_DELAYS_MS[attempt]);
    }
  }

  async function dispatchProjectScenarioEvent(eventId: string, fields: Record<string, string> = {}) {
    if (globalErrorVisible) {
      return { ok: false as const, error: "event_unavailable" };
    }
    const sessionToken = uiState.sessionToken;
    if (!sessionToken) {
      return { ok: false as const, error: "unauthorized" };
    }
    const result = await recordBackgroundScenarioEvent(sessionToken, eventId, { fields }, {
      stopWhenLocked: false,
      returnRejection: true
    });
    if (globalErrorVisible) {
      return { ok: false as const, error: "event_unavailable" };
    }
    if (!result?.ok) {
      return { ok: false as const, error: result?.error ?? "event_unavailable" };
    }
    applyPlayerState(result.playerState);
    enqueuePresentation(result.presentation);
    return { ok: true as const };
  }

  function handleProjectStageError(error: unknown) {
    showGlobalError(error, { supportCode: "AP-STAGE" });
  }

  function recordAudioPlaybackComplete(detail: { contentId?: string; attachmentId?: string } | undefined) {
    if (qaMode || (!detail?.contentId && !detail?.attachmentId) || !uiState.sessionToken) {
      return;
    }

    void recordBackgroundScenarioEvent(uiState.sessionToken, "audio_playback_completed", detail).then((result) => {
      if (!globalErrorVisible && result?.ok) {
        applyPlayerState(result.playerState);
        enqueuePresentation(result.presentation);
      }
    });
  }

  function handleAudioCueReached(event: Event) {
    const detail = (event as CustomEvent<{ contentId?: string; cueIndex?: number }>).detail;
    recordAudioCueReached(detail);
  }

  function recordAudioCueReached(detail: { contentId?: string; cueIndex?: number } | undefined) {
    if (qaMode || !detail?.contentId || typeof detail.cueIndex !== "number" || !uiState.sessionToken) {
      return;
    }

    void recordBackgroundScenarioEvent(uiState.sessionToken, "audio_cue_reached", detail).then((result) => {
      if (!globalErrorVisible && result?.ok) {
        applyPlayerState(result.playerState);
        enqueuePresentation(result.presentation);
      }
    });
  }

  function radioPlaybackId(itemId: string) {
    return `radio:${itemId}`;
  }

  function currentRadioPlaybackMatches(requestId: number, itemId: string, audioKey: string) {
    return radioPlayback.requestId === requestId && radioPlayback.itemId === itemId && radioPlayback.audioKey === audioKey;
  }

  function setRadioPlaybackProgress(requestId: number, itemId: string, audioKey: string, currentMs: number, durationMs: number, force = false) {
    if (!currentRadioPlaybackMatches(requestId, itemId, audioKey) || !radioPlayback.active) {
      return;
    }

    const now = Date.now();
    if (!force && now - lastRadioPlaybackProgressAt < RADIO_PLAYBACK_PROGRESS_INTERVAL_MS) {
      return;
    }

    lastRadioPlaybackProgressAt = now;
    radioPlayback = {
      ...radioPlayback,
      currentMs,
      durationMs
    };
  }

  async function startRadioPlayback(request: RadioPlaybackStartRequest) {
    const { item, audioKey, segments, cues } = request;
    if (!segments.length) {
      return false;
    }

    const requestId = ++radioPlaybackSerial;
    const contentId = radioContentId(item);
    radioPlaybackLoadingItemId = item.id;
    lastRadioPlaybackProgressAt = 0;
    radioPlayback = {
      itemId: item.id,
      contentId,
      audioKey,
      currentMs: 0,
      durationMs: 0,
      active: false,
      requestId
    };

    const started = await playAudio({
      id: radioPlaybackId(item.id),
      segments,
      cues,
      onStarted: ({ durationMs }) => {
        if (!currentRadioPlaybackMatches(requestId, item.id, audioKey)) {
          return;
        }
        radioPlaybackLoadingItemId = "";
        radioPlayback = {
          ...radioPlayback,
          currentMs: 0,
          durationMs,
          active: true
        };
      },
      onProgress: ({ currentMs, durationMs }) => {
        setRadioPlaybackProgress(requestId, item.id, audioKey, currentMs, durationMs);
      },
      onCue: (cue) => {
        if (currentRadioPlaybackMatches(requestId, item.id, audioKey)) {
          recordAudioCueReached({ contentId, cueIndex: cue.index });
        }
      },
      onEnded: () => {
        if (!currentRadioPlaybackMatches(requestId, item.id, audioKey)) {
          return;
        }
        setRadioPlaybackProgress(requestId, item.id, audioKey, radioPlayback.durationMs, radioPlayback.durationMs, true);
        radioPlayback = emptyRadioPlaybackState(requestId);
        radioPlaybackLoadingItemId = "";
        recordAudioPlaybackComplete({ contentId });
      },
      onStop: () => {
        if (currentRadioPlaybackMatches(requestId, item.id, audioKey)) {
          radioPlayback = emptyRadioPlaybackState(requestId);
          radioPlaybackLoadingItemId = "";
        }
      },
      onError: () => {
        if (currentRadioPlaybackMatches(requestId, item.id, audioKey)) {
          radioPlayback = emptyRadioPlaybackState(requestId);
          radioPlaybackLoadingItemId = "";
        }
      }
    });

    if (!started && currentRadioPlaybackMatches(requestId, item.id, audioKey)) {
      radioPlayback = emptyRadioPlaybackState(requestId);
      radioPlaybackLoadingItemId = "";
    }

    return started;
  }

  function stopRadioPlayback(item?: RadioEpisodeItem) {
    const itemId = item?.id ?? radioPlayback.itemId;
    if (item && radioPlayback.itemId && radioPlayback.itemId !== item.id && radioPlaybackLoadingItemId !== item.id) {
      return;
    }

    radioPlaybackSerial += 1;
    radioPlaybackLoadingItemId = "";
    if (itemId) {
      stopAudioPlayback("radio_stop", radioPlaybackId(itemId));
    }
    radioPlayback = emptyRadioPlaybackState(radioPlaybackSerial);
  }

  async function refreshRadioAudio() {
    const token = uiState.sessionToken;
    const generation = playerOperationGeneration;
    if (token) await refreshPlayerStateWithRetry(token, "AP-STATE", () => uiState.sessionToken === token && playerOperationGeneration === generation);
  }

  function completeIncomingCall(callId: string) {
    const call = activeIncomingCall;

    if (!call || call.id !== callId) {
      return;
    }

    locallyCompletedIncomingCallIds = [...locallyCompletedIncomingCallIds, call.id];

    if (incomingCall?.id === call.id) {
      incomingCall = undefined;
    }

    if (uiState.sessionToken && !qaMode) {
      void recordBackgroundScenarioEvent(uiState.sessionToken, "incoming_call_completed", { callId: call.id }).then((result) => {
        if (!globalErrorVisible && result?.ok) {
          applyPlayerState(result.playerState);
          enqueuePresentation(result.presentation);
        }
      });
    }

    shadeOpen = false;
    noiseVisible = false;
    window.clearTimeout(noiseTimer);

    closeApp();
  }

  function openBlockedCallHistory() {
    triggerNoise();
    trackEvent({ name: "locked_app", appId: "phone" });
  }

  function beginAppSession(app: AppCatalogItem, focusContentId = "") {
    shadeOpen = false;
    focusedContentId = focusContentId;
    focusedTalkHistoryRepairId = "";
    focusedContentRequestId += 1;
    transientAssistantMessage = undefined;
    suppressedContentOpenKeys = [];

    if (!app.available) {
      triggerNoise();
      trackEvent({ name: "locked_app", appId: app.id });
      recordBlockedContentLink(app.id, focusContentId || app.id, "app_unavailable");
      return false;
    }

    requestSearchAgentClose();
    activeAppId = app.id;
    trackEvent({ name: "app_open", appId: app.id });
    pushCurrentPhoneRoute(appRoute(app.id, focusContentId));

    return true;
  }

  // ホームから開いた時の表示。一覧始まりのアプリは一覧(空)、詳細始まりのアプリは前回の項目、
  // なければ先頭の項目。開けない項目しかなければ一覧にする。
  function appStartContentId(appId: AppId) {
    if (LIST_START_APP_IDS.includes(appId)) {
      return "";
    }
    const last = uiState.lastContentByAppId[appId] ?? "";
    if (!DETAIL_START_APP_IDS.includes(appId)) {
      return last;
    }
    const items: Array<{ id: string; contentId?: string; corrupted?: boolean; url?: string }> = appId === "messages"
      ? deviceState.messages
      : appId === "chat"
        ? deviceState.chatThreads
        : deviceState.browserTabs;
    const openable = (item: (typeof items)[number] | undefined) => item && !item.corrupted && (appId !== "browser" || item.url);
    const lastItem = items.find((item) => item.id === last || item.contentId === last);
    const start = openable(lastItem) ? lastItem : openable(items[0]) ? items[0] : undefined;
    return start ? start.contentId ?? start.id : "";
  }

  function openApp(app: AppCatalogItem) {
    if (beginAppSession(app, appStartContentId(app.id)) && app.initialState && app.initialState !== "normal") {
      void handleContentOpen(app.id, app.id, { ignoreSuppression: true, skipRemember: true });
    }
  }

  async function openAppContent(app: AppCatalogItem, contentId: string) {
    shadeOpen = false;
    transientAssistantMessage = undefined;
    suppressedContentOpenKeys = [];

    if (!app.available) {
      triggerNoise();
      trackEvent({ name: "locked_app", appId: app.id });
      recordBlockedContentLink(app.id, contentId || app.id, "app_unavailable");
      return false;
    }

    if (inFlightContentOpenKeys.includes(contentOpenKey(app.id, contentId))) {
      return false;
    }
    const canNavigate = captureContentNavigation();
    const opened = await openContentFromExplicitNavigation(app.id, contentId);

    if (!opened || !canNavigate()) return false;
    focusOpenedContent(app.id, contentId);
    return true;
  }

  function recordBlockedContentLink(appId: AppId, attemptedContentId: string, notice: "blocked_link" | "app_unavailable" = "blocked_link") {
    showAssistantNotice(notice, appId);

    if (!uiState.sessionToken) {
      return;
    }

    void recordScenarioEvent(uiState.sessionToken, "blocked_content_link_opened", {
      contentId: appId,
      fields: { attemptedContentId }
    })
      .then((result) => {
        if (result.ok) {
          applyPlayerState(result.playerState);
          enqueuePresentation(result.presentation);
        } else {
          applyErrorPlayerState(result);
        }
      })
      .catch(() => {});
  }

  function showAssistantNotice(notice: AssistantNotice, appId?: AppId) {
    const message = selectAssistantMessage(playerState?.assistantMessages ?? [], assistantNoticeTriggers(notice, appId));
    if (!message) return;
    assistantNoticeSerial += 1;
    showTransientAssistantMessage({
      ...message,
      id: `${message.id}:${assistantNoticeSerial}`,
      notice,
      surface: activeAppId ?? "home"
    });
  }

  function selectSearchOpenFailureMessage() {
    return selectAssistantMessage(playerState?.assistantMessages ?? [], ["search_open_failed"])?.body ?? "";
  }

  function showAlbumMediaAddedAssistantMessage() {
    showAssistantNotice("album_added");
  }

  function hasNewAlbumContent(previousState: PlayerState | null, nextState: PlayerState) {
    if (!previousState) {
      return false;
    }

    const previousContentIds = repairedAlbumContentIds(previousState);
    return [...repairedAlbumContentIds(nextState)].some((contentId) => !previousContentIds.has(contentId));
  }

  function queueAlbumMediaAddedAssistant(appId: AppId, contentId: string | undefined, previousState: PlayerState | null, nextState: PlayerState) {
    if ((appId !== "messages" && appId !== "chat") || !contentId) {
      return;
    }

    if (!hasNewAlbumContent(previousState, nextState)) {
      return;
    }

    const key = albumMediaAddedAssistantKey(appId, contentId);
    if (!pendingAlbumMediaAddedAssistantKeys.includes(key)) {
      pendingAlbumMediaAddedAssistantKeys = [...pendingAlbumMediaAddedAssistantKeys, key];
    }
  }

  function consumeAlbumMediaAddedAssistant(appId: AppId, contentId: string | undefined) {
    if ((appId !== "messages" && appId !== "chat") || !contentId) {
      return false;
    }

    const key = albumMediaAddedAssistantKey(appId, contentId);
    if (!pendingAlbumMediaAddedAssistantKeys.includes(key)) {
      return false;
    }

    pendingAlbumMediaAddedAssistantKeys = pendingAlbumMediaAddedAssistantKeys.filter((item) => item !== key);
    return true;
  }

  function showTransientAssistantMessage(message: TransientAssistantMessage) {
    transientAssistantMessage = message;
  }

  function repairedAlbumContentIds(state: PlayerState | null) {
    return new Set(
      (state?.contentStates ?? [])
        .filter((item) => item.appId === "photos" && (item.state === "repaired" || item.state === "unlocked"))
        .map((item) => item.contentId)
    );
  }

  async function handleContentOpen(
    appId: AppId,
    contentId: string | undefined,
    options: {
      ignoreSuppression?: boolean;
      rememberAfterAccepted?: boolean;
      skipRemember?: boolean;
      clearDisplayedTalkAfterApply?: boolean;
      throwOnRetryableError?: boolean;
      mediaContentIds?: string[];
    } = {}
  ) {
    if (!contentId) {
      return false;
    }

    if (!options.rememberAfterAccepted && !options.skipRemember) {
      rememberAppContent(appId, contentId);
    }

    const key = contentOpenKey(appId, contentId);
    if (!options.ignoreSuppression && suppressedContentOpenKeys.includes(key)) {
      suppressedContentOpenKeys = suppressedContentOpenKeys.filter((item) => item !== key);
      if (options.rememberAfterAccepted && !options.skipRemember) {
        rememberAppContent(appId, contentId);
      }
      return true;
    }

    if (qaMode || !uiState.sessionToken) {
      if (options.rememberAfterAccepted && !options.skipRemember) {
        rememberAppContent(appId, contentId);
      }
      return true;
    }

    if (inFlightContentOpenKeys.includes(key)) {
      return false;
    }

    const sessionToken = uiState.sessionToken;
    inFlightContentOpenKeys = [...inFlightContentOpenKeys, key];
    const talkReadCursors = pendingTalkReadCursorPayload();
    const previousState = playerState;
    try {
      for (let attempt = 0; ; attempt += 1) {
        try {
          const result = await recordContentOpened(sessionToken, {
            appId,
            contentId,
            ...(options.mediaContentIds?.length ? { mediaContentIds: options.mediaContentIds } : {})
          }, talkReadCursors);
          if (result.ok) {
            clearSyncedTalkReadCursors(talkReadCursors);
            const currentState = playerState;
            const applied = applyPlayerState(result.playerState);
            const acceptedOlderResponse = Boolean(
              !applied
              && currentState
              && result.playerState.stateVersion < currentState.stateVersion
              && result.playerState.revision === currentState.revision
              && result.playerState.clientRevision === currentState.clientRevision
            );
            if (!applied && !acceptedOlderResponse) {
              return false;
            }
            enqueuePresentation(result.presentation);
            if (result.presentation?.sequence) {
              return false;
            }
            if (options.clearDisplayedTalkAfterApply) {
              displayedTalkTarget = null;
            }
            if (options.rememberAfterAccepted && !options.skipRemember) {
              rememberAppContent(appId, contentId);
            }
            if (applied) {
              queueAlbumMediaAddedAssistant(appId, contentId, previousState, result.playerState);
            }
            return true;
          }

          applyErrorPlayerState(result);
          const retryable = result.retryable === true || (result.status === 409 && result.error === "conflict");
          if (!retryable) {
            return false;
          }
          if (options.throwOnRetryableError) {
            throw new Error(`content_open_failed:${result.error}`);
          }
          if (attempt >= PROGRESSION_RETRY_DELAYS_MS.length) {
            showGlobalError(result.error, { supportCode: "AP-STATE" });
            return false;
          }
        } catch (error) {
          if (options.throwOnRetryableError) {
            throw error;
          }
          if (attempt >= PROGRESSION_RETRY_DELAYS_MS.length) {
            showGlobalError(error, { supportCode: "AP-STATE" });
            return false;
          }
        }

        if (uiState.sessionToken !== sessionToken || uiState.locked) {
          return false;
        }
        await waitMs(PROGRESSION_RETRY_DELAYS_MS[attempt]);
      }
    } finally {
      inFlightContentOpenKeys = inFlightContentOpenKeys.filter((item) => item !== key);
    }
  }

  function openContentFromExplicitNavigation(appId: AppId, contentId: string) {
    return handleContentOpen(appId, contentId, {
      ignoreSuppression: true,
      rememberAfterAccepted: true
    });
  }

  async function handleCalendarContentOpen(contentId: string) {
    const sessionToken = uiState.sessionToken;
    const generation = playerOperationGeneration;
    const canContinue = () => Boolean(sessionToken)
      && sessionToken === uiState.sessionToken
      && generation === playerOperationGeneration
      && !uiState.locked
      && !globalErrorVisible
      && !activeIncomingCall
      && pendingPresentationSequenceCount === 0;
    if (!canContinue()) return false;
    // 一件の重複・利用不能と、残りの開封処理を中断すべき状態を区別する。
    syncPhoneHistoryContent("calendar", contentId);
    await handleContentOpen("calendar", contentId);
    return canContinue();
  }

  // 1画面アプリは表示中の項目の切り替えを報告する。履歴の段は表示に合わせて置き換える。
  function handleSingleScreenContentOpen(appId: AppId, contentId: string) {
    syncPhoneHistoryContent(appId, contentId);
    void handleContentOpen(appId, contentId);
  }

  async function handleContentMediaObserved(appId: AppId, contentId: string | undefined, mediaContentIds: string[]) {
    if (!contentId || qaMode || !uiState.sessionToken) {
      return;
    }

    const mediaKey = mediaObservedKey(appId, contentId);
    if (inFlightMediaObservedKeys.includes(mediaKey)) {
      return;
    }

    inFlightMediaObservedKeys = [...inFlightMediaObservedKeys, mediaKey];
    const previousState = playerState;
    try {
      const result = await recordContentMediaObserved(uiState.sessionToken, { appId, contentId, mediaContentIds });
      if (result.ok) {
        if (applyPlayerState(result.playerState)) {
          queueAlbumMediaAddedAssistant(appId, contentId, previousState, result.playerState);
        }
      } else {
        applyErrorPlayerState(result);
      }
    } catch {
      // 開きっぱなしスレッドのアルバム同期補助なので、通信失敗時は次回の変化か再開封に委ねる。
    } finally {
      inFlightMediaObservedKeys = inFlightMediaObservedKeys.filter((item) => item !== mediaKey);
    }
  }

  function handleVisibleMediaObserved(appId: AppId, contentId: string | undefined) {
    if (consumeAlbumMediaAddedAssistant(appId, contentId)) {
      showAlbumMediaAddedAssistantMessage();
    }
  }

  function setComposerPhotoDraftActive(appId: AppId, active: boolean) {
    if (appId !== "messages" && appId !== "chat") {
      return;
    }

    composerPhotoDraftByApp = { ...composerPhotoDraftByApp, [appId]: active };

    if (!active) {
      return;
    }

    const nextState = clearAlbumAssistantStateForPhotoDraft({
      appId,
      pendingKeys: pendingAlbumMediaAddedAssistantKeys,
      transientMessage: transientAssistantMessage
    });
    pendingAlbumMediaAddedAssistantKeys = nextState.pendingKeys;
    transientAssistantMessage = nextState.transientMessage;
  }

  function handleTalkRead(talkId: string, messageId: string) {
    if (!talkId || !messageId || !localTalkReadCursorCanAdvance(talkId, messageId)) {
      return;
    }

    persist({
      localTalkReadCursors: {
        ...uiState.localTalkReadCursors,
        [talkId]: messageId
      },
      pendingTalkReadCursors:
        qaMode || !uiState.sessionToken
          ? uiState.pendingTalkReadCursors
          : {
              ...uiState.pendingTalkReadCursors,
              [talkId]: messageId
            }
    });
  }

  function handleDisplayedTalkChange(appId: DisplayedTalkTarget["appId"], contentId: string) {
    handleDisplayedContentChange(appId, contentId);
    if (!contentId) {
      if (displayedTalkTarget?.appId === appId) {
        displayedTalkTarget = null;
      }
      return;
    }

    if (displayedTalkTarget?.appId === appId && displayedTalkTarget.contentId === contentId) {
      return;
    }

    displayedTalkTarget = { appId, contentId };
  }

  function openNotification(notificationId: string) {
    const notification = deviceState.notifications.find((item) => item.id === notificationId);

    if (!notification) {
      return;
    }

    // 同じ通知の再選択では、先行する開封をclose要求で取り消さない。
    if (!uiState.locked && inFlightContentOpenKeys.includes(contentOpenKey(notification.appId, notification.targetContentId))) {
      return;
    }
    requestSearchAgentClose();
    if (notificationToast?.id === notificationId) {
      notificationToast = null;
    }
    openNotificationApp(notification);
  }

  function openNotificationApp(notification: NotificationItem) {
    const app = apps.find((item) => item.id === notification.appId);

    if (!app) {
      return;
    }

    if (uiState.locked) {
      pendingNotificationOpen = { appId: app.id, contentId: notification.targetContentId };
      return;
    }

    void openAppContent(app, notification.targetContentId);
  }

  function closeApp() {
    const returningHome = activeAppId !== null || shadeOpen;
    clearPhoneRoute();

    if (returningHome) {
      pushCurrentPhoneRoute({ kind: "home" });
      refreshPlayerStateOnHomeIfStale();
    }
  }

  async function handleSearchAgentSend(message: string, options: TalkSendOptions = {}) {
    const talk = searchAgentTalkView;
    if (!uiState.sessionToken || !talk || !talk.canPost) {
      return { ok: false, error: "今は送信できません。" };
    }
    const turnKey = currentTurnKey(talk.talkId);
    if (!turnKey) {
      return { ok: false, error: "送信状態を更新してください。" };
    }
    const recentMessages = talk.messages
      .slice(-4)
      .map((item) => item.kind === "message"
        ? { speaker: item.sender === "owner" ? "player" : talk.label, body: item.body }
        : {
            speaker: talk.label,
            body: item.results.length
              ? `検索結果: ${item.results.map((result) => result.title || result.contentId).join("、")}`
              : "検索結果: 該当なし"
          });
    let result: Awaited<ReturnType<typeof sendTalkMessage>>;
    try {
      result = await sendTalkMessage(uiState.sessionToken, talk.talkId, turnKey, message, [], recentMessages, options);
    } catch {
      return { ok: false, error: "送信に失敗しました。" };
    }
    if (!result.ok) {
      applyErrorPlayerState(result);
      if (result.status === 503 && result.error === "llm_unavailable") {
        showGlobalError(result.error, { supportCode: "AP-LLM" });
      }
      return { ok: false, error: "送信に失敗しました。" };
    }
    applyPlayerState(result.playerState);
    if (result.stale) {
      return { ok: false, error: "会話が更新されました。内容を確認してもう一度送信してください。" };
    }
    enqueuePresentation(result.presentation);
    return { ok: true };
  }

  async function handleOpenSearchAgentResult(result: SearchAgentSearchResult) {
    if (!uiState.sessionToken) {
      return false;
    }

    const canNavigate = captureContentNavigation();
    const targetWasRepaired = isSearchAgentResultAlreadyRepaired(result);
    const parentWasCorrupted = playerState?.visibleDeviceState.apps?.find((app) => app.id === result.appId)?.corrupted === true;
    const historyTalkId = result.targetKind === "talk_history" ? result.targetTalkId ?? "" : "";
    const opened = await handleContentOpen(result.appId, result.contentId, {
      ignoreSuppression: true,
      rememberAfterAccepted: !historyTalkId,
      skipRemember: Boolean(historyTalkId),
      clearDisplayedTalkAfterApply: displayedTalkTarget !== null && displayedTalkTarget.appId !== result.appId
    });

    if (opened && canNavigate()) {
      if (result.targetKind === "app") {
        // アプリ自体を開いた結果は、ホームから開いた時と同じ画面にする。
        focusAppContent(result.appId, appStartContentId(result.appId));
      } else {
        focusOpenedContent(result.appId, historyTalkId || result.contentId);
      }
      if (historyTalkId) {
        focusedTalkHistoryRepairId = result.contentId;
        rememberAppContent(result.appId, historyTalkId);
      }
      const parentWasRepaired = parentWasCorrupted
        && playerState?.visibleDeviceState.apps?.some((app) => app.id === result.appId && app.available && app.corrupted !== true);
      // 開いた先の画面に案内の候補があれば、修復の案内よりそちらを優先する。
      if (
        result.repairable
        && (parentWasRepaired || (!targetWasRepaired && isSearchAgentResultAlreadyRepaired(result)))
        && !hasAssistantCandidate(playerState?.assistantMessages ?? [], `screen:${result.appId}`)
      ) {
        showAssistantNotice(historyTalkId ? "history_repaired" : "repaired", result.appId);
      }
    }
    return opened;
  }

  function isSearchAgentResultAlreadyRepaired(result: SearchAgentSearchResult) {
    if (result.targetKind === "app") {
      const app = playerState?.visibleDeviceState.apps?.find((item) => item.id === result.appId);
      return Boolean(app?.available && app.corrupted !== true);
    }

    return Boolean(
      playerState?.contentStates.some(
        (item) => item.contentId === result.contentId && (item.state === "repaired" || item.state === "unlocked")
      )
    );
  }

  function currentTalk(talkId: string) {
    return playerState?.talks.find((talk) => talk.talkId === talkId) ?? null;
  }

  function searchAgentTalkViewFor(state: PlayerState | null): SearchAgentTalkView | null {
    const talk = state?.talks.find((item) => item.kind === "search_agent");
    if (!talk) return null;
    return {
      talkId: talk.talkId,
      label: talk.label?.trim() || String(projectConstants["search_agent.name"] ?? "ナビ"),
      messages: state?.searchAgentMessages ?? [],
      canPost: talk.canPost,
      inputVisible: talk.inputVisible,
      inputVisibleAfterSeq: talk.inputVisibleAfterSeq,
      inputEnabled: talk.inputEnabled,
      inputEnabledAfterSeq: talk.inputEnabledAfterSeq,
      ...(talk.quickRepliesClosedSeq ? { quickRepliesClosedSeq: talk.quickRepliesClosedSeq } : {})
    };
  }

  function currentTurnKey(talkId: string) {
    return currentTalk(talkId)?.turnKey ?? "";
  }

  function currentCanPost(talkId: string) {
    return currentTalk(talkId)?.canPost ?? false;
  }

  function messagesForTalkKind(state: PlayerState | null, kind: TalkKind) {
    if (!state) {
      return [];
    }
    return kind === "sms" ? state.smsMessages : state.chatMessages;
  }

  function newOtherTalkMessages(kind: TalkKind, talkId: string, nextState: PlayerState, previousState: PlayerState | null) {
    const previousIds = new Set(
      messagesForTalkKind(previousState, kind)
        .filter((message) => message.talkId === talkId)
        .map((message) => message.id)
    );

    return messagesForTalkKind(nextState, kind).filter(
      (message) => message.talkId === talkId && message.sender === "other" && !previousIds.has(message.id)
    );
  }

  function startPendingTalkSend(kind: TalkKind, talkId: string, message: string) {
    pendingTalkMessageCounter += 1;
    // 仮表示も送信開始時の作中時計を捕捉する。sentAtは記録順用の実時刻のままにする。
    const displayTime = String(projectConstants["talk.clock"]) === "scenario" && playerState
      ? talkDisplayTimeLabel({ date: playerState.scenarioTime.date, time: playerState.scenarioTime.timeLabel })
      : undefined;
    const pendingMessage: PendingTalkMessage = {
      kind,
      id: `${kind}_pending_${pendingTalkMessageCounter}`,
      talkId,
      sender: "owner",
      senderName: kind === "chat" ? "あなた" : null,
      body: message,
      attachment: null,
      sentAt: new Date().toISOString(),
      ...(displayTime ? { displayTime } : {})
    };

    pendingTalkMessages = [
      ...pendingTalkMessages.filter((item) => !(item.kind === kind && item.talkId === talkId)),
      ...(message ? [pendingMessage] : [])
    ];
    replyDelayAnchorsByThread = {
      ...replyDelayAnchorsByThread,
      [talkId]: {
        waiting: true
      }
    };
  }

  function clearReplyDelayAnchor(talkId: string) {
    if (!(talkId in replyDelayAnchorsByThread)) {
      return;
    }

    const { [talkId]: _removed, ...nextAnchors } = replyDelayAnchorsByThread;
    replyDelayAnchorsByThread = nextAnchors;
  }

  function finishPendingTalkSend(kind: TalkKind, talkId: string) {
    pendingTalkMessages = pendingTalkMessages.filter((item) => !(item.kind === kind && item.talkId === talkId));
    clearReplyDelayAnchor(talkId);
  }

  function inputStateMap(talkIds: readonly string[]) {
    const visibleTalkIds = new Set(talkIds);
    return Object.fromEntries(
      (playerState?.talks ?? [])
        .filter((talk) => visibleTalkIds.has(talk.talkId))
        .map((talk) => [talk.talkId, {
          canPost: talk.canPost,
          inputVisible: talk.inputVisible,
          inputVisibleAfterSeq: talk.inputVisibleAfterSeq,
          inputEnabled: talk.inputEnabled,
          inputEnabledAfterSeq: talk.inputEnabledAfterSeq,
          ...(talk.quickRepliesClosedSeq ? { quickRepliesClosedSeq: talk.quickRepliesClosedSeq } : {})
        } satisfies TalkInputState])
    ) as Record<string, TalkInputState>;
  }

  function shareTargetsForTalks(
    messageThreads: MessageThread[],
    chatThreads: ChatAppThread[],
    messageInputStates: Record<string, TalkInputState>,
    chatInputStates: Record<string, TalkInputState>,
    chatAuthGate: DeviceState["chatAuthGate"]
  ): TalkShareTarget[] {
    const messageTargets = messageThreads
      .filter((thread) => {
        const input = messageInputStates[thread.id];
        return !thread.corrupted && input?.canPost && input.inputEnabled && input.inputVisible;
      })
      .map((thread) => ({
        kind: "sms" as const,
        talkId: thread.id,
        label: thread.contactName,
        appLabel: "メッセージ"
      }));
    const chatTargets = chatAuthGate
      ? []
      : chatThreads
          .filter((thread) => {
            const input = chatInputStates[thread.id];
            return !thread.corrupted && input?.canPost && input.inputEnabled && input.inputVisible;
          })
          .map((thread) => ({
            kind: "chat" as const,
            talkId: thread.id,
            label: thread.roomName,
            appLabel: "チャット"
          }));

    return [...messageTargets, ...chatTargets];
  }

  $: messageInputStateByThread = inputStateMap(deviceState.messages.map((thread) => thread.id));
  $: chatInputStateByThread = inputStateMap(deviceState.chatThreads.map((thread) => thread.id));
  $: sendablePhotos = deviceState.photos.filter((photo) => (photo.imageUrl || photo.audioUrl || photo.videoUrl) && !photo.corrupted);
  $: radioShareTargets = shareTargetsForTalks(deviceState.messages, deviceState.chatThreads, messageInputStateByThread, chatInputStateByThread, deviceState.chatAuthGate);

  function gameOverMessageDelayMs(message: { delayMs?: number }) {
    if (typeof message.delayMs === "number" && Number.isFinite(message.delayMs)) {
      return Math.max(0, Math.min(message.delayMs, 8000));
    }
    return 0;
  }

  function gameOverOverlayDelayMs(messages: Array<{ sender: "owner" | "other"; delayMs?: number }>) {
    let totalMessageDelay = 0;

    for (const message of messages) {
      if (message.sender === "owner") {
        continue;
      }

      totalMessageDelay += gameOverMessageDelayMs(message);
    }

    return Math.max(
      GAME_OVER_OVERLAY_MIN_DELAY_MS,
      Math.min(GAME_OVER_OVERLAY_MAX_DELAY_MS, totalMessageDelay + GAME_OVER_OVERLAY_PADDING_MS)
    );
  }

  function waitMs(ms: number) {
    return new Promise<void>((resolve) => {
      window.setTimeout(resolve, ms);
    });
  }

  function showGameOver(
    payload: GameOverPayload,
    options: { kind: TalkKind; talkId: string; previousState: PlayerState | null; nextState: PlayerState } | null = null
  ) {
    resetPhoneHistoryBoundary();
    gameOverReasonMessage = payload.reasonMessage ?? "";

    if (payload.kind === "generic") {
      temporaryTalkMessages = [];
      gameOverTalk = null;
      gameOverVisible = false;
      gameOverReturning = false;
      appModalOpen = false;
      shadeOpen = false;
      notificationToast = null;

      const messages = options
        ? newOtherTalkMessages(options.kind, options.talkId, options.nextState, options.previousState)
        : [];
      window.clearTimeout(gameOverOverlayTimer);
      gameOverOverlayTimer = window.setTimeout(() => {
        if (!gameOverTalk) {
          gameOverVisible = true;
        }
      }, gameOverOverlayDelayMs(messages));
      return;
    }

    const appId: AppId = payload.kind === "chat" ? "chat" : "messages";
    requestSearchAgentClose();
    temporaryTalkMessages = payload.messages;
    gameOverTalk = { talkId: payload.talkId, kind: payload.kind };
    gameOverVisible = false;
    gameOverReturning = false;
    activeAppId = appId;
    focusedContentId = payload.talkId;
    focusedTalkHistoryRepairId = "";
    focusedContentRequestId += 1;
    shadeOpen = false;
    appModalOpen = false;
    notificationToast = null;

    window.clearTimeout(gameOverOverlayTimer);
    gameOverOverlayTimer = window.setTimeout(() => {
      if (gameOverTalk?.talkId === payload.talkId) {
        gameOverVisible = true;
      }
    }, gameOverOverlayDelayMs(payload.messages));
  }

  async function dismissGameOver() {
    if (gameOverReturning) {
      return;
    }

    const resolveSequence = presentationSequenceResolve;
    const generation = presentationGeneration;
    const source = gameOverTalk;
    gameOverReturning = true;
    window.clearTimeout(gameOverOverlayTimer);

    if (source) {
      activeAppId = source.kind === "chat" ? "chat" : "messages";
      focusedContentId = source.talkId;
      focusedTalkHistoryRepairId = "";
      focusedContentRequestId += 1;
      appModalOpen = false;
      shadeOpen = false;
    }

    try {
      await Promise.all([
        !qaMode && uiState.sessionToken
          ? refreshPlayerState(
              uiState.sessionToken,
              () => presentationGeneration === generation && presentationSequenceResolve === resolveSequence
            ).catch(() => undefined)
          : Promise.resolve(),
        waitMs(GAME_OVER_RETURN_BLACKOUT_MIN_MS)
      ]);
    } finally {
      if (presentationSequenceResolve === resolveSequence) {
        temporaryTalkMessages = [];
        gameOverVisible = false;
        gameOverTalk = null;
        gameOverReasonMessage = "";
        gameOverReturning = false;
        replaceCurrentPhoneRoute(currentPhoneRoute());
        presentationSequenceResolve = null;
      }
      resolveSequence?.();
    }
  }

  function showAllClear(
    payload: AllClearPayload,
    options: { kind: TalkKind; talkId: string; previousState: PlayerState | null; nextState: PlayerState } | null = null
  ) {
    resetPhoneHistoryBoundary();
    allClearTarget = payload.target;
    allClearAutoplay = payload.autoplay;
    allClearVisible = false;
    allClearReturning = false;
    appModalOpen = false;
    shadeOpen = false;
    notificationToast = null;

    const messages = options
      ? newOtherTalkMessages(options.kind, options.talkId, options.nextState, options.previousState)
      : [];
    const delayMs = options ? gameOverOverlayDelayMs(messages) : gameOverOverlayDelayMs([]);

    window.clearTimeout(allClearOverlayTimer);
    allClearOverlayTimer = window.setTimeout(() => {
      if (allClearTarget?.appId === payload.target.appId && allClearTarget.contentId === payload.target.contentId) {
        allClearVisible = true;
      }
    }, delayMs);
  }

  function openAllClearTarget(target: AllClearPayload["target"], autoplay: boolean) {
    appModalOpen = false;
    notificationToast = null;
    noiseVisible = false;
    window.clearTimeout(noiseTimer);

    focusOpenedContent(target.appId, target.contentId);
    void openContentFromExplicitNavigation(target.appId, target.contentId);

    if (autoplay && target.appId === "radio") {
      radioAutoplayContentId = target.contentId;
      radioAutoplayRequestId += 1;
    }
  }

  async function dismissAllClear() {
    if (allClearReturning) {
      return;
    }

    const resolveSequence = presentationSequenceResolve;
    const generation = presentationGeneration;
    const target = allClearTarget;
    const autoplay = allClearAutoplay;
    allClearReturning = true;
    window.clearTimeout(allClearOverlayTimer);

    try {
      await Promise.all([
        !qaMode && uiState.sessionToken
          ? refreshPlayerState(
              uiState.sessionToken,
              () => presentationGeneration === generation && presentationSequenceResolve === resolveSequence
            ).catch(() => undefined)
          : Promise.resolve(),
        waitMs(ALL_CLEAR_RETURN_WHITEOUT_MIN_MS)
      ]);

      if (presentationSequenceResolve === resolveSequence && target) {
        openAllClearTarget(target, autoplay);
      }
    } finally {
      if (presentationSequenceResolve === resolveSequence) {
        allClearVisible = false;
        allClearTarget = null;
        allClearAutoplay = false;
        allClearReturning = false;
        presentationSequenceResolve = null;
      }
      resolveSequence?.();
    }
  }

  function talkContentId(kind: TalkKind, talkId: string, state: PlayerState | null = playerState) {
    const threads = state?.visibleDeviceState
      ? kind === "sms"
        ? (state.visibleDeviceState.messages ?? [])
        : (state.visibleDeviceState.chatThreads ?? [])
      : kind === "sms"
        ? deviceState.messages
        : deviceState.chatThreads;
    return threads.find((thread) => thread.id === talkId)?.contentId ?? talkId;
  }

  function recentMessagesForTalk(kind: TalkKind, talkId: string) {
    const thread = kind === "sms"
      ? deviceState.messages.find((item) => item.id === talkId)
      : deviceState.chatThreads.find((item) => item.id === talkId);
    return (thread?.messages ?? []).filter((item) => item.body).slice(-2).map((item) => {
      const speaker = item.sender === "owner"
        ? "player"
        : ("senderName" in item ? item.senderName : thread && "contactName" in thread ? thread.contactName : "other");
      return { speaker: typeof speaker === "string" ? speaker : "other", body: item.body };
    });
  }

  async function handleTalkSend(kind: TalkKind, talkId: string, message: string, cannotPostError: string, options: TalkSendOptions = {}) {
    if (!uiState.sessionToken) {
      return { ok: false, error: "送信できません。" };
    }
    if (!currentCanPost(talkId)) {
      return { ok: false, error: cannotPostError };
    }

    const turnKey = currentTurnKey(talkId);

    if (!turnKey) {
      return { ok: false, error: "送信状態を更新してください。" };
    }

    startPendingTalkSend(kind, talkId, options.display ?? message);

    let result: Awaited<ReturnType<typeof sendTalkMessage>>;
    const talkReadCursors = pendingTalkReadCursorPayload();
    try {
      result = await sendTalkMessage(
        uiState.sessionToken,
        talkId,
        turnKey,
        message,
        talkReadCursors,
        recentMessagesForTalk(kind, talkId),
        options
      );
    } catch {
      finishPendingTalkSend(kind, talkId);
      return { ok: false, error: "送信に失敗しました。" };
    }

    if (!result.ok) {
      finishPendingTalkSend(kind, talkId);
      applyErrorPlayerState(result);
      if (result.status === 503 && result.error === "llm_unavailable") {
        showGlobalError(result.error, { supportCode: "AP-LLM" });
      }
      return { ok: false, error: "送信に失敗しました。" };
    }

    clearSyncedTalkReadCursors(talkReadCursors);
    const previousState = playerState;
    finishPendingTalkSend(kind, talkId);

    const applied = applyPlayerState(result.playerState);
    if (result.stale) {
      return { ok: false, error: "会話が更新されました。内容を確認してもう一度送信してください。" };
    }
    enqueuePresentation(result.presentation, {
      kind,
      talkId,
      previousState,
      nextState: result.playerState
    });
    if (applied) {
      queueAlbumMediaAddedAssistant(kind === "sms" ? "messages" : "chat", talkContentId(kind, talkId, result.playerState), previousState, result.playerState);
    }
    return { ok: true };
  }

  async function handleSmsSend(talkId: string, message: string, options: TalkSendOptions = {}) {
    return handleTalkSend("sms", talkId, message, "この会話には返信できません。", options);
  }

  async function requestContentUnlock(contentId: string, password: string): Promise<Awaited<ReturnType<typeof unlockContent>>> {
    if (globalErrorVisible) return { ok: false, error: "unlock_unavailable" };
    const sessionToken = uiState.sessionToken;
    const generation = playerOperationGeneration;
    if (!sessionToken) return { ok: false, error: "unauthorized" };
    let result: Awaited<ReturnType<typeof unlockContent>>;
    try {
      result = await unlockContent(sessionToken, contentId, password);
    } catch {
      return { ok: false, error: "unlock_unavailable" };
    }
    if (globalErrorVisible || generation !== playerOperationGeneration || sessionToken !== uiState.sessionToken) {
      return { ok: false, error: "unlock_unavailable" };
    }
    if (!result.ok) {
      applyErrorPlayerState(result);
      return result;
    }
    applyPlayerState(result.playerState);
    enqueuePresentation(result.presentation);
    return result;
  }

  async function unlockProjectContent(contentId: string, password: string) {
    const result = await requestContentUnlock(contentId, password);
    return result.ok ? { ok: true as const } : { ok: false as const, error: result.error };
  }

  async function handleContentUnlock(contentId: string, password: string) {
    if (!uiState.sessionToken) return { ok: false, error: "ロック解除後に開けます。" };
    const result = await requestContentUnlock(contentId, password);
    if (!result.ok) return { ok: false, error: result.status === 400 && result.error === "invalid"
      ? "パスワードを確認してください。" : "開けませんでした。もう一度お試しください。" };
    return { ok: true };
  }

  async function handleChatAuthLinkRequest() {
    if (!uiState.sessionToken || !deviceState.chatAuthGate) {
      return { ok: false, error: "送信できません。" };
    }

    let result: Awaited<ReturnType<typeof recordScenarioEvent>>;
    try {
      result = await recordScenarioEvent(uiState.sessionToken, "chat_auth_link_requested");
    } catch {
      return { ok: false, error: "送信に失敗しました。" };
    }

    if (!result.ok) {
      applyErrorPlayerState(result);
      return { ok: false, error: "送信に失敗しました。" };
    }

    applyPlayerState(result.playerState);
    enqueuePresentation(result.presentation);
    return { ok: true };
  }

  async function openTalkMessageLink(
    talkId: string,
    messageRef: string,
    segmentIndex: number,
    options: { backLinkSource: TalkBackLinkAppId | null; linkId?: string }
  ) {
    if (!uiState.sessionToken) {
      return;
    }

    const canNavigate = captureContentNavigation();
    let result: Awaited<ReturnType<typeof openMessageLink>>;
    try {
      result = await openMessageLink(uiState.sessionToken, {
        talkId,
        messageRef,
        segmentIndex,
        ...(options.linkId ? { linkId: options.linkId } : {})
      });
    } catch {
      return;
    }
    if (!result.ok) {
      applyErrorPlayerState(result);
      if (result.status === 409 && result.error === "not_available" && canNavigate()) {
        return "not_available" as const;
      }
      return;
    }

    if (!applyPlayerState(result.playerState)) {
      return;
    }
    enqueuePresentation(result.presentation);
    if (result.presentation?.sequence) return;
    if (!canNavigate()) return;
    if (!result.target) return;
    const targetAppId = result.target.appId;
    focusOpenedContent(targetAppId, result.target.contentId);
    showTalkBackLink(options.backLinkSource, targetAppId);
    notificationToast = null;
    void openContentFromExplicitNavigation(targetAppId, result.target.contentId);
  }

  async function handleMessageLinkOpen(talkId: string, messageRef: string, segmentIndex: number) {
    const backLinkSource = activeAppId === "messages" || activeAppId === "chat" ? activeAppId : null;
    const segment = [...deviceState.messages, ...deviceState.chatThreads].find(thread => thread.id === talkId)
      ?.messages.find(message => message.id === messageRef)?.segments?.[segmentIndex];
    const result = await openTalkMessageLink(talkId, messageRef, segmentIndex, { backLinkSource });
    if (result === "not_available" && segment?.kind === "link" && "appId" in segment) {
      const app = apps.find(item => item.id === segment.appId);
      recordBlockedContentLink(segment.appId, segment.contentId, app?.available === false ? "app_unavailable" : "blocked_link");
    }
  }

  function handleSearchAgentMessageLink(talkId: string, messageRef: string, segmentIndex: number, linkId?: string) {
    return openTalkMessageLink(talkId, messageRef, segmentIndex, { backLinkSource: null, linkId });
  }

  async function handleChatSend(talkId: string, message: string, options: TalkSendOptions = {}) {
    return handleTalkSend("chat", talkId, message, "このルームには投稿できません。", options);
  }

  function handleRadioShareContent(target: TalkShareTarget, content: { contentId: string; title: string }) {
    const appId: AppId = target.kind === "chat" ? "chat" : "messages";
    requestSearchAgentClose();
    shareDraftRequestId += 1;
    pendingShareDraft = {
      requestId: shareDraftRequestId,
      kind: target.kind,
      talkId: target.talkId,
      appId: "radio",
      contentId: content.contentId,
      title: content.title
    };
    activeAppId = appId;
    focusedContentId = target.talkId;
    focusedTalkHistoryRepairId = "";
    focusedContentRequestId += 1;
    shadeOpen = false;
    appModalOpen = false;
    notificationToast = null;
    transientAssistantMessage = undefined;
    trackEvent({ name: "app_open", appId });
    pushCurrentPhoneRoute({ kind: "app", appId, contentId: target.talkId });
  }

  function consumePendingShareDraft(requestId: number) {
    if (pendingShareDraft?.requestId === requestId) {
      pendingShareDraft = null;
    }
  }

  function handleOpenSharedContent(appId: AppId, contentId: string) {
    const backLinkSource = activeAppId === "messages" || activeAppId === "chat" ? activeAppId : null;
    focusOpenedContent(appId, contentId);
    showTalkBackLink(backLinkSource, appId);
    void openContentFromExplicitNavigation(appId, contentId);
  }

  function openRadioPlayback() {
    const radioApp = apps.find((app) => app.id === "radio");
    if (!radioApp) {
      return;
    }
    if (radioPlayback.active) {
      radioPlaybackFocusRequestId += 1;
    }
    if (activeAppId !== "radio") {
      openApp(radioApp);
    }
  }

  function albumMediaContentId(attachment: MessageAttachment | undefined): string {
    if (!attachment) {
      return "";
    }
    if (!apps.some((app) => app.id === "photos" && app.available)) {
      return "";
    }
    if (attachment.kind === "locked") {
      return attachment.locked ? "" : albumMediaContentId(attachment.unlockedMedia);
    }
    if (!isAlbumMediaAttachment(attachment)) return "";
    // 関連contentとアルバム行先を混同せず、未指定の候補を先頭一致で推測しない。
    if (!attachment.albumContentId) return "";
    const photo = sendablePhotos.find(item => (item.contentId ?? item.id) === attachment.albumContentId);
    return photo && !(attachment.kind === "image" && photo.mediaKind) ? attachment.albumContentId : "";
  }

  function isAlbumMediaAttachment(
    attachment: MessageAttachment
  ): attachment is Extract<MessageAttachment, { kind: "image" | "audio" | "video" }> {
    return attachment.kind === "image" || attachment.kind === "audio" || attachment.kind === "video";
  }

  function handleOpenAlbumMedia(attachment: MessageAttachment | undefined) {
    const contentId = albumMediaContentId(attachment);
    if (!contentId) {
      return;
    }

    const photosApp = apps.find((app) => app.id === "photos");
    if (!photosApp?.available) {
      triggerNoise();
      return;
    }

    const backLinkSource = activeAppId === "messages" || activeAppId === "chat" ? activeAppId : null;
    void openAppContent(photosApp, contentId).then((opened) => {
      if (opened) {
        showTalkBackLink(backLinkSource, "photos");
      }
    });
  }

  function radioFormSubmitErrorMessage(error: string | undefined) {
    if (error === "message_rejected") {
      return "不適切な内容のため送信できません。";
    }
    if (error === "not_ready") {
      return "まだ投稿できません。";
    }
    return "投稿の送信に失敗しました。";
  }

  async function handleSubmitRadioForm(formId: string, fields: Record<string, string>) {
    if (!uiState.sessionToken) {
      return { ok: false, error: "unauthorized", message: "投稿を送信できません。" };
    }

    const result = await submitRadioForm(uiState.sessionToken, formId, fields);

    if (!result.ok) {
      applyErrorPlayerState(result);
      return { ok: false, error: result.error, message: radioFormSubmitErrorMessage(result.error) };
    }

    applyPlayerState(result.playerState);
    enqueuePresentation(result.presentation);
    const gameOver = result.presentation?.sequence?.type === "game_over";
    return { ok: true, gameOver };
  }

</script>

<div class="stage" class:game-stage={!outOfGameVisible} class:out-game-stage={outOfGameVisible}>
  {#if globalErrorVisible}
    <div class="out-game-dialog out-game-dialog--error">
      <GlobalErrorScreen message={globalErrorMessage} supportCode={globalErrorSupportCode} memoryMode={isMemoryStorage} />
    </div>
  {:else if holdScreenRequired}
    <div class="out-game-dialog out-game-dialog--hold">
      <StartConfirmationScreen variant="hold" />
    </div>
  {:else if startConfirmationRequired}
    <div class="out-game-dialog">
      <StartConfirmationScreen browserMode={playerMode !== "server"} staticMode={playerMode === "static"} memoryMode={isMemoryStorage} notices={String(publicProjectSettings["start_confirmation.notices"] ?? "")} onConfirm={confirmStart} />
    </div>
  {:else if playerPasscodeEntryRequired}
    <div class="out-game-dialog">
      <PlayerPasscodeScreen passcodeLength={browserAccessCodeRequired ? 8 : pinLength} browserMode={browserAccessCodeRequired} initialError={accessCodeEntryError} onSubmit={authenticatePlayerPasscode} />
    </div>
  {:else}
    {#snippet phone(presentation: PhonePresentation)}
      <PhoneStage mode={presentation.mode} let:frameOnly>
        <PhoneFrame
          {deviceState}
          {apps}
          {frameOnly}
          osName={String(projectConstants["device.os_name"] ?? "XStoryPhone")}
          searchAgentName={String(projectConstants["search_agent.name"] ?? "ナビ")}
          searchAgentSpriteUrl={String(publicProjectSettings["search_agent.sprite_url"] ?? "").trim()}
          assistantVisible={!uiState.locked && !appModalOpen && !assistantHiddenByComposerPhotoDraft(activeAppId, composerPhotoDraftByApp)}
          assistantSurfaceKey={assistantSurfaceKey}
          assistantSurfaceMessage={assistantSurfaceMessage}
          {selectSearchOpenFailureMessage}
          {shadeOpen}
          homeButtonVisible={!uiState.locked && (activeAppId !== null || shadeOpen)}
          backLinkLabel={visibleTalkBackLink ? TALK_BACK_LINK_LABELS[visibleTalkBackLink.sourceAppId] : ""}
          radioPlaybackActive={!uiState.locked && radioPlayback.active}
          searchAgentPeeking={!uiState.locked}
          searchAgentTalk={searchAgentTalkView}
          searchAgentDelayMemoryKey={localPlayerMemoryKey(playerMode, uiState.sessionToken)}
          {searchAgentCloseRequestId}
          {searchAgentRestoreRequest}
          onSearchAgentOpenChange={handleSearchAgentOpenChange}
          onSearchAgentScrollChange={handleSearchAgentScrollChange}
          contentStates={playerState?.contentStates ?? []}
          incomingCall={activeIncomingCall}
          wallpaperUrl={deviceState.wallpaperUrl ?? ""}
          wallpaperVisible={uiState.locked || activeAppId === null}
          presentationEffectActive={presentationEffectActive || noiseVisible}
          onHome={closeApp}
          onBackLink={openTalkBackLink}
          onOpenRadioPlayback={openRadioPlayback}
          onToggleShade={() => (shadeOpen = !shadeOpen)}
          onCompleteCall={completeIncomingCall}
          onSearchAgentSend={handleSearchAgentSend}
          onOpenSearchAgentMessageLink={handleSearchAgentMessageLink}
          onOpenSearchAgentResult={handleOpenSearchAgentResult}
        >
      {#key routeKey}
        <div class="route-surface" bind:this={phoneHistorySurface}>
          {#if uiState.locked}
            <LockScreen
              {deviceState}
              {apps}
              pinLength={lockScreenPinLength}
              unlockMethod={deviceLockMethod === "fixed-pin" ? "fixed-pin" : "player-passcode"}
              onUnlock={unlockDevice}
              onOpenNotification={openNotification}
            />
          {:else if activeApp?.id === "phone"}
            <PhoneApp
              callLogs={deviceState.callLogs}
              focusContentId={focusedContentId}
              focusContentRequestId={focusedContentRequestId}
              onNavigate={(contentId) => handleAppNavigate("phone", contentId)}
              onDisplayedContentChange={(contentId) => handleDisplayedContentChange("phone", contentId)}
              onContentOpen={(contentId) => void handleContentOpen("phone", contentId)}
              onBlockedContentOpen={(contentId) => handleBlockedContentTap("phone", contentId)}
              onNoise={openBlockedCallHistory}
            />
          {:else if activeApp?.id === "messages"}
          <MessagesApp
            threads={deviceState.messages}
            photos={sendablePhotos}
            focusContentId={focusedContentId}
            focusContentRequestId={focusedContentRequestId}
            focusHistoryRepairId={focusedTalkHistoryRepairId}
            delayMemoryKey={localPlayerMemoryKey(playerMode, uiState.sessionToken)}
            initialDateLabel={TALK_INITIAL_DATE_LABEL}
            initialShareDraft={pendingShareDraft?.kind === "sms" ? pendingShareDraft : null}
            inputStateByThread={messageInputStateByThread}
            replyDelayAnchorsByThread={replyDelayAnchorsByThread}
            onSend={handleSmsSend}
            onInitialShareDraftConsumed={consumePendingShareDraft}
            onOpenSharedContent={handleOpenSharedContent}
            albumMediaContentId={albumMediaContentId}
            onOpenAlbumMedia={handleOpenAlbumMedia}
            onUnlockAttachment={handleContentUnlock}
            onOpenMessageLink={handleMessageLinkOpen}
            onContentOpen={(contentId, mediaContentIds) => void handleContentOpen("messages", contentId, { mediaContentIds })}
            onMediaObserved={(contentId, mediaContentIds) => void handleContentMediaObserved("messages", contentId, mediaContentIds)}
            onVisibleMediaObserved={(contentId) => handleVisibleMediaObserved("messages", contentId)}
            onRead={(talkId, messageId) => void handleTalkRead(talkId, messageId)}
            onDisplayedThreadChange={(contentId) => handleDisplayedTalkChange("messages", contentId)}
            onNavigate={(contentId) => handleAppNavigate("messages", contentId)}
            onBlockedContentOpen={(contentId) => handleBlockedContentTap("messages", contentId)}
            onPickerOpenChange={(open) => (appModalOpen = open)}
            onPhotoDraftChange={(active) => setComposerPhotoDraftActive("messages", active)}
          />
          {:else if activeApp?.id === "photos"}
            <AlbumApp
              photos={deviceState.photos}
              focusContentId={focusedContentId}
              focusContentRequestId={focusedContentRequestId}
              onNavigate={(contentId) => handleAppNavigate("photos", contentId)}
              onDisplayedContentChange={(contentId) => handleDisplayedContentChange("photos", contentId)}
              onContentOpen={(contentId) => void handleContentOpen("photos", contentId)}
              onBlockedContentOpen={(contentId) => handleBlockedContentTap("photos", contentId)}
            />
          {:else if activeApp?.id === "notes"}
            <NotesApp
              notes={deviceState.notes}
              focusContentId={focusedContentId}
              focusContentRequestId={focusedContentRequestId}
              onNavigate={(contentId) => handleAppNavigate("notes", contentId)}
              onDisplayedContentChange={(contentId) => handleDisplayedContentChange("notes", contentId)}
              onContentOpen={(contentId) => void handleContentOpen("notes", contentId)}
              onBlockedContentOpen={(contentId) => handleBlockedContentTap("notes", contentId)}
            />
          {:else if activeApp?.id === "mail"}
            <MailApp
              mails={deviceState.mails}
              focusContentId={focusedContentId}
              focusContentRequestId={focusedContentRequestId}
              onNavigate={(contentId) => handleAppNavigate("mail", contentId)}
              onDisplayedContentChange={(contentId) => handleDisplayedContentChange("mail", contentId)}
              onContentOpen={(contentId) => void handleContentOpen("mail", contentId)}
              onBlockedContentOpen={(contentId) => handleBlockedContentTap("mail", contentId)}
            />
          {:else if activeApp?.id === "calendar"}
            <CalendarApp
              events={deviceState.calendarEvents}
              currentDate={deviceState.currentDate}
              focusContentId={focusedContentId}
              focusContentRequestId={focusedContentRequestId}
              onContentOpen={handleCalendarContentOpen}
              onNoise={triggerNoise}
            />
          {:else if activeApp?.id === "radio"}
            <RadioApp
              items={deviceState.radioItems}
              focusContentId={focusedContentId}
              focusContentRequestId={focusedContentRequestId}
              autoplayContentId={radioAutoplayContentId}
              autoplayRequestId={radioAutoplayRequestId}
              shareTargets={radioShareTargets}
              playbackItemId={radioPlayback.active ? radioPlayback.itemId : ""}
              playbackAudioKey={radioPlayback.audioKey}
              playbackCurrentMs={radioPlayback.currentMs}
              playbackDurationMs={radioPlayback.durationMs}
              playbackLoadingItemId={radioPlaybackLoadingItemId}
              playbackRequestId={radioPlayback.requestId}
              playbackFocusRequestId={radioPlaybackFocusRequestId}
              onStartPlayback={startRadioPlayback}
              onStopPlayback={stopRadioPlayback}
              onRefresh={refreshRadioAudio}
              onShareContent={handleRadioShareContent}
              onSubmitRadioForm={handleSubmitRadioForm}
              onContentOpen={(contentId) => handleSingleScreenContentOpen("radio", contentId)}
              onBlockedContentOpen={(contentId) => handleBlockedContentTap("radio", contentId)}
              onNoise={triggerNoise}
              onModalOpenChange={(open) => (appModalOpen = open)}
            />
          {:else if activeApp?.id === "chat"}
            <ChatApp
            threads={deviceState.chatThreads}
            authGate={deviceState.chatAuthGate}
            photos={sendablePhotos}
            initialDateLabel={TALK_INITIAL_DATE_LABEL}
            focusContentId={focusedContentId}
            focusContentRequestId={focusedContentRequestId}
            focusHistoryRepairId={focusedTalkHistoryRepairId}
            delayMemoryKey={localPlayerMemoryKey(playerMode, uiState.sessionToken)}
            initialShareDraft={pendingShareDraft?.kind === "chat" ? pendingShareDraft : null}
            inputStateByThread={chatInputStateByThread}
            replyDelayAnchorsByThread={replyDelayAnchorsByThread}
            onSend={handleChatSend}
            onInitialShareDraftConsumed={consumePendingShareDraft}
            onOpenSharedContent={handleOpenSharedContent}
            albumMediaContentId={albumMediaContentId}
            onOpenAlbumMedia={handleOpenAlbumMedia}
            onAuthLinkRequest={handleChatAuthLinkRequest}
            onUnlockAttachment={handleContentUnlock}
            onOpenMessageLink={handleMessageLinkOpen}
            onContentOpen={(contentId, mediaContentIds) => void handleContentOpen("chat", contentId, { mediaContentIds })}
            onMediaObserved={(contentId, mediaContentIds) => void handleContentMediaObserved("chat", contentId, mediaContentIds)}
            onVisibleMediaObserved={(contentId) => handleVisibleMediaObserved("chat", contentId)}
            onRead={(talkId, messageId) => void handleTalkRead(talkId, messageId)}
            onDisplayedThreadChange={(contentId) => handleDisplayedTalkChange("chat", contentId)}
            onNavigate={(contentId) => handleAppNavigate("chat", contentId)}
            onBlockedContentOpen={(contentId) => handleBlockedContentTap("chat", contentId)}
            onPickerOpenChange={(open) => (appModalOpen = open)}
            onPhotoDraftChange={(active) => setComposerPhotoDraftActive("chat", active)}
            />
          {:else if activeApp?.id === "browser"}
            <BrowserApp
              tabs={deviceState.browserTabs}
              pages={browserPages}
              focusContentId={focusedContentId}
              focusContentRequestId={focusedContentRequestId}
              onNavigate={(contentId) => handleAppNavigate("browser", contentId)}
              onNavigatePage={handleBrowserPageNavigate}
              onDisplayedContentChange={(contentId) => handleDisplayedContentChange("browser", contentId)}
              onContentOpen={(contentId) => void handleContentOpen("browser", contentId)}
              onBlockedContentOpen={(contentId) => handleBlockedContentTap("browser", contentId)}
              onNoise={triggerNoise}
            />
          {:else if activeApp && isProjectAppId(activeApp.id)}
            <ProjectAppHost
              appId={activeApp.id}
              items={deviceState.projectApps?.[activeApp.id] ?? []}
              context={projectStageContext}
              focusContentId={focusedContentId}
              focusContentRequestId={focusedContentRequestId}
              onContentOpen={(contentId) => handleSingleScreenContentOpen(activeApp.id, contentId)}
              onBlockedContentOpen={(contentId) => recordBlockedContentLink(activeApp.id, contentId)}
              onNoise={triggerNoise}
            />
          {:else}
            <HomeScreen {apps} {deviceState} {unreadAppIds} onOpenApp={openApp} onOpenNotification={openNotification} />
          {/if}
        </div>
      {/key}

      <NotificationShade
        {apps}
        notifications={deviceState.notifications}
        batteryLevel={deviceState.batteryLevel}
        signalLabel={deviceState.signalLabel}
        open={shadeOpen && !uiState.locked}
        protectionAction={shadeProtectionAction}
        onProtectionAction={handleProtectionAction}
        onOpenNotification={openNotification}
      />
      <svelte:fragment slot="overlay">
        {#if notificationToast}
          <NotificationToast notification={notificationToast} {apps} onOpen={() => openNotification(notificationToast?.id ?? "")} />
        {/if}
        <NoiseOverlay visible={noiseVisible} />
        <PresentationEffectOverlay
          bind:this={presentationEffectOverlay}
          onActiveChange={(active) => (presentationEffectActive = active)}
        />
      </svelte:fragment>
        </PhoneFrame>
      </PhoneStage>
    {/snippet}
    <svelte:boundary onerror={handleProjectStageError}>
      <ProjectStage context={projectStageContext} {phone} />
    </svelte:boundary>
    <GameOverOverlay
      visible={gameOverVisible}
      returning={gameOverReturning}
      titleText="GAME OVER"
      imageUrl={String(publicProjectSettings["effect.game_over_image_url"] ?? "").trim()}
      reasonMessage={gameOverReasonMessage}
      onDismiss={() => void dismissGameOver()}
    />
    <AllClearOverlay
      visible={allClearVisible}
      returning={allClearReturning}
      titleText="ALL CLEAR"
      imageUrl={String(publicProjectSettings["effect.all_clear_image_url"] ?? "").trim()}
      label={ALL_CLEAR_LABEL}
      ariaLabel={allClearReturning ? "オールクリア後の移動中" : "オールクリア後に移動"}
      onDismiss={() => void dismissAllClear()}
    />
  {/if}
</div>

<style>
  .stage {
    display: grid;
    min-height: 100dvh;
    place-items: center;
    padding: 12px;
  }

  .game-stage {
    display: block;
    padding: 0;
    background: #000;
  }

  .route-surface {
    min-height: 0;
    height: 100%;
    animation: route-in 110ms ease-out both;
  }

  @keyframes route-in {
    from {
      transform: translateY(4px) scale(0.998);
    }

    to {
      transform: translateY(0) scale(1);
    }
  }

  @media (max-width: 520px) {
    .stage {
      padding: 0;
    }
  }
</style>
