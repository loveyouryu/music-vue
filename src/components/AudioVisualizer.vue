<template>
    <div id="interaction-overlay">
        <div class="sakura-rotate" style="font-size: 50px; margin-bottom: 20px">
            🌸
        </div>
        <p style="font-weight: bold">点击开启音乐之旅</p>
    </div>

    <!-- 播放列表遮罩层 - 覆盖整个body -->
    <div
        class="playlist-overlay"
        id="playlistOverlay"
        style="display: none"
    ></div>

    <!-- 播放列表容器 - 覆盖整个body -->
    <div
        class="playlist-container"
        id="playlistContainer"
        style="display: none"
    >
        <div
            class="resize-handle resize-handle-n"
            data-direction="n"
        ></div>
        <div
            class="resize-handle resize-handle-s"
            data-direction="s"
        ></div>
        <div
            class="resize-handle resize-handle-e"
            data-direction="e"
        ></div>
        <div
            class="resize-handle resize-handle-w"
            data-direction="w"
        ></div>
        <div
            class="resize-handle resize-handle-ne"
            data-direction="ne"
        ></div>
        <div
            class="resize-handle resize-handle-nw"
            data-direction="nw"
        ></div>
        <div
            class="resize-handle resize-handle-se"
            data-direction="se"
        ></div>
        <div
            class="resize-handle resize-handle-sw"
            data-direction="sw"
        ></div>
        <div class="playlist-header">
            <span>📁 音频文件列表</span>
            <button class="playlist-close" onclick="togglePlaylist()">
                ×
            </button>
        </div>
        <div class="playlist-content" id="playlistContent">
            <!-- 音频文件列表将在这里动态生成 -->
        </div>
    </div>

    <div class="container">
        <h1>🌸 音频可视化播放器</h1>

        <div class="visualizer-container">
            <canvas id="visualizer"></canvas>
        </div>

        <div class="controls">
            <div id="url-zone">
                <input
                    type="text"
                    class="url-input"
                    id="urlInput"
                    placeholder="输入音频直链..."
                />
                <button class="btn-main" id="urlInputBtn">加载解析</button>
            </div>

            <div class="track-info">
                <div class="track-name" id="trackName">等待播放中...</div>
            </div>

            <div class="player-controls">
                <button
                    class="control-btn play-pause paused"
                    id="playPauseBtn"
                    title="播放/暂停"
                >
                    <div class="play-icon"></div>
                    <div class="pause-icon"></div>
                </button>
                <button
                    class="btn-main"
                    onclick="document.getElementById('audioFile').click()"
                >
                    选择文件
                </button>
                <button
                    class="btn-main"
                    onclick="document.getElementById('folderInput').click()"
                >
                    选择文件夹
                </button>
                <button
                    class="btn-main"
                    id="playlistToggleBtn"
                    onclick="togglePlaylist()"
                >
                    播放列表
                </button>
                <input
                    type="file"
                    id="audioFile"
                    accept="audio/*"
                    style="display: none"
                    title="选择音频文件"
                />
                <input
                    type="file"
                    id="folderInput"
                    webkitdirectory
                    directory
                    multiple
                    style="display: none"
                    title="选择文件夹"
                    data-top-level-only="true"
                />
            </div>

            <div class="progress-container">
                <span id="currentTime">0:00</span>
                <div class="progress-bar" id="progressBar">
                    <div class="progress" id="progress"></div>
                </div>
                <span id="duration">0:00</span>
            </div>

            <div class="bottom-settings">
                <div class="setting-group">
                    <button class="setting-btn active" data-mode="bars">
                        条形
                    </button>
                    <button class="setting-btn" data-mode="wave">波形</button>
                    <button class="setting-btn" data-mode="circle">圆形</button>
                </div>
                <div class="volume-box">
                    <span style="font-size: 12px">🔊</span>
                    <input
                        type="range"
                        id="volumeRange"
                        min="0"
                        max="1"
                        step="0.01"
                        value="1.0"
                    />
                </div>
            </div>
        </div>
    </div>

    <div id="audioFormatAlert" class="audio-alert">
        <div class="alert-content">
            <div class="alert-icon">🎵</div>
            <div class="alert-text">
                <h3>音频格式不支持</h3>
                <p>
                    请选择音频文件（如 .mp3, .wav, .ogg, .m4a, .flac
                    等）或有效的音频链接。
                </p>
            </div>
            <button class="alert-close" onclick="hideAudioAlert()">×</button>
        </div>
    </div>
</template>

<script setup>
// ============================================================================
// 常量定义
// ============================================================================
const SUPPORTED_AUDIO_EXTENSIONS = [
    ".mp3",
    ".wav",
    ".ogg",
    ".m4a",
    ".flac",
    ".aac",
    ".webm",
    ".mp4",
    ".m4b",
    ".opus",
    ".3gp",
    ".amr",
    ".aiff",
    ".wma",
];

const SUPPORTED_AUDIO_MIME_TYPES = [
    "audio/mpeg",
    "audio/wav",
    "audio/ogg",
    "audio/mp4",
    "audio/flac",
    "audio/aac",
    "audio/webm",
    "audio/x-m4a",
    "audio/x-flac",
    "audio/x-aiff",
    "audio/x-ms-wma",
    "audio/opus",
];

const CONFIG = {
    ANALYSER_FFT_SIZE: 512,
    FADE_SPEED: 0.95,
    RISE_SPEED: 0.15,
    BAR_WIDTH_MULTIPLIER: 2.5,
    BAR_HEIGHT_MULTIPLIER: 0.8,
    CIRCLE_RADIUS_MULTIPLIER: 0.4,
    CIRCLE_BAR_HEIGHT_MULTIPLIER: 0.8,
    WAVE_LINE_WIDTH: 3,
    WAVE_BASE_AMPLITUDE: 0.3,
    WAVE_DYNAMIC_RANGE: 0.4,
    CIRCLE_LINE_WIDTH: 3,
};

const STORAGE_KEYS = {
    VISUAL_MODE: "audioVisualizerMode",
    PLAYLIST: "audioPlaylist",
    PLAYLIST_POSITION: "audioPlaylistPosition",
    CURRENT_TRACK_INDEX: "audioCurrentTrackIndex",
};

// ============================================================================
// 音频可视化类
// ============================================================================
class AudioVisualizer {
    constructor() {
        // DOM 元素缓存
        this.elements = {
            canvas: document.getElementById("visualizer"),
            trackName: document.getElementById("trackName"),
            playPauseBtn: document.getElementById("playPauseBtn"),
            progressBar: document.getElementById("progressBar"),
            progress: document.getElementById("progress"),
            currentTime: document.getElementById("currentTime"),
            duration: document.getElementById("duration"),
            volumeRange: document.getElementById("volumeRange"),
            playlistContainer: document.getElementById("playlistContainer"),
            playlistContent: document.getElementById("playlistContent"),
            audioFormatAlert: document.getElementById("audioFormatAlert"),
        };

        // Canvas 上下文
        this.canvas = this.elements.canvas;
        this.ctx = this.canvas.getContext("2d");

        // 音频相关
        this.audio = new Audio();
        this.audio.crossOrigin = "anonymous";
        this.audio.volume = 1.0;
        this.audioContext = null;
        this.analyser = null;

        // 可视化状态
        this.visualMode =
            localStorage.getItem(STORAGE_KEYS.VISUAL_MODE) || "bars";
        this.isPlaying = false;
        this.currentDataArray = null;
        this.fadeSpeed = CONFIG.FADE_SPEED;
        this.riseSpeed = CONFIG.RISE_SPEED;

        // 播放列表
        this.playlist = [];
        this.currentTrackIndex = -1;

        // 拖拽和调整大小状态
        this.dragState = {
            isDragging: false,
            isResizing: false,
            resizeDirection: null,
            dragStartX: 0,
            dragStartY: 0,
            dragStartLeft: 0,
            dragStartTop: 0,
            dragStartWidth: 0,
            dragStartHeight: 0,
        };

        // Blob URL 管理
        this.blobUrls = [];

        // 初始化
        this.init();
    }
    init() {
        this.resize();
        window.onresize = () => this.resize();
        // 处理 URL 输入框的显示逻辑
        const urlParams = new URLSearchParams(window.location.search);
        if (urlParams.get("urlinput") === "true") {
            document.getElementById("url-zone").style.display = "flex";
        }
        // 加载保存的播放列表信息
        this.loadSavedPlaylist();
        // 加载保存的播放列表位置和大小
        this.loadPlaylistPosition();
        // 立即检查URL参数，如果无效则显示提示
        const audioUrl = urlParams.get("url");
        if (audioUrl && !this.isAudioUrl(audioUrl)) {
            // 延迟显示弹窗，确保DOM完全加载
            setTimeout(() => {
                this.showAudioAlert(
                    "链接不是有效的音频格式。请使用 .mp3, .wav, .ogg, .m4a 等音频文件链接。"
                );
            }, 100);
        }
        // 点击进入
        document.getElementById("interaction-overlay").onclick = (e) => {
            e.currentTarget.style.display = "none";
            this.setupAudioContext();
            // 检查是否有传入的URL参数，有则自动加载
            if (audioUrl) {
                // 再次验证URL是否为音频格式（虽然已经验证过，但为了安全）
                if (!this.isAudioUrl(audioUrl)) {
                    this.showAudioAlert(
                        "链接不是有效的音频格式。请使用 .mp3, .wav, .ogg, .m4a 等音频文件链接。"
                    );
                    return;
                }
                this.loadAudio(audioUrl); // 不传入名称参数，让方法自动从URL提取
            }
        };
        this.setupEventListeners();
        this.setupKeyboardListener();
        this.setupDragAndResize();
        // 根据保存的visualMode设置按钮初始状态
        this.setInitialButtonState();
    }
    setupAudioContext() {
        if (!this.audioContext) {
            this.audioContext = new (window.AudioContext ||
                window.webkitAudioContext)();
            this.analyser = this.audioContext.createAnalyser();
            const source = this.audioContext.createMediaElementSource(
                this.audio
            );
            source.connect(this.analyser);
            this.analyser.connect(this.audioContext.destination);
            this.analyser.fftSize = CONFIG.ANALYSER_FFT_SIZE;
        }
        if (this.audioContext.state === "suspended") {
            this.audioContext.resume();
        }
    }
    resize() {
        this.canvas.width = this.canvas.parentElement.clientWidth;
        this.canvas.height = this.canvas.parentElement.clientHeight;
    }
    loadAudio(url, name) {
        if (!this.isAudioUrl(url)) {
            this.showAudioAlert(
                "格式错误",
                "链接不是有效的音频格式。请使用 .mp3, .wav, .ogg, .m4a 等音频文件链接。"
            );
            return;
        }

        this.setupAudioContext();
        this.audio.src = url;

        // 如果没有提供名称，尝试从 URL 中提取文件名
        const displayName = name || this.extractFileNameFromUrl(url);
        if (this.elements.trackName) {
            this.elements.trackName.textContent = displayName;
        }

        this.audio.onerror = (e) => {
            console.error("音频加载错误:", e);
            const errorMessage = this.getAudioErrorMessage(this.audio.error);
            this.showAudioAlert("加载错误", errorMessage);
        };

        this.audio.play().catch((e) => {
            console.error("播放错误:", e);
            this.handlePlaybackError(e);
        });
    }

    getAudioErrorMessage(error) {
        if (!error) return "音频加载失败。";

        const errorMessages = {
            [error.MEDIA_ERR_ABORTED]: "音频加载被中止。",
            [error.MEDIA_ERR_NETWORK]:
                "网络错误导致音频加载失败。请检查网络连接。",
            [error.MEDIA_ERR_DECODE]:
                "音频解码失败。文件可能已损坏或格式不被支持。",
            [error.MEDIA_ERR_SRC_NOT_SUPPORTED]:
                "音频源不被支持。请检查文件格式或URL是否正确。",
        };

        return errorMessages[error.code] || "音频加载失败。";
    }

    handlePlaybackError(error) {
        const errorHandlers = {
            NotAllowedError: [
                "需要用户交互",
                "需要用户交互才能播放音频。请点击播放按钮。",
            ],
            NotSupportedError: [
                "格式不支持",
                "音频格式不被支持。请尝试其他格式。",
            ],
        };

        const [title, message] = errorHandlers[error.name] || [
            "播放失败",
            `播放失败：${error.message}`,
        ];
        this.showAudioAlert(title, message);
    }
    setupEventListeners() {
        const {
            playPauseBtn,
            progress,
            currentTime,
            duration,
            progressBar,
            volumeRange,
        } = this.elements;

        // 播放/暂停按钮
        playPauseBtn.onclick = () => {
            this.setupAudioContext();
            if (this.audio.paused) this.audio.play();
            else this.audio.pause();
        };

        // 音频播放事件
        this.audio.onplay = () => {
            playPauseBtn.classList.remove("paused");
            playPauseBtn.classList.add("playing");
            this.isPlaying = true;
            this.render();
        };

        // 音频暂停事件
        this.audio.onpause = () => {
            playPauseBtn.classList.remove("playing");
            playPauseBtn.classList.add("paused");
            this.isPlaying = false;
            this.render();
        };

        // 时间更新事件
        this.audio.ontimeupdate = () => {
            const p = (this.audio.currentTime / this.audio.duration) * 100;
            progress.style.width = p + "%";
            currentTime.textContent = this.formatTime(this.audio.currentTime);
            if (!isNaN(this.audio.duration)) {
                duration.textContent = this.formatTime(this.audio.duration);
            }
        };

        // 进度条点击跳转
        progressBar.onclick = (e) => {
            const rect = e.currentTarget.getBoundingClientRect();
            const percent = (e.clientX - rect.left) / rect.width;
            this.audio.currentTime = percent * this.audio.duration;
        };

        // 进度条悬停显示圆点
        progressBar.addEventListener("mouseenter", () => {
            const dot = document.createElement("div");
            dot.className = "progress-dot";
            progressBar.appendChild(dot);
            this.updateProgressDotPosition();
        });

        progressBar.addEventListener("mousemove", () => {
            this.updateProgressDotPosition();
        });

        progressBar.addEventListener("mouseleave", () => {
            const dot = progressBar.querySelector(".progress-dot");
            if (dot) {
                progressBar.removeChild(dot);
            }
        });

        // 音量控制
        volumeRange.oninput = (e) => {
            this.audio.volume = e.target.value;
        };

        // 可视化模式切换
        document.querySelectorAll("[data-mode]").forEach((btn) => {
            btn.onclick = () => {
                document
                    .querySelectorAll("[data-mode]")
                    .forEach((b) => b.classList.remove("active"));
                btn.classList.add("active");
                this.visualMode = btn.dataset.mode;
                localStorage.setItem(STORAGE_KEYS.VISUAL_MODE, this.visualMode);
                this.render();
            };
        });
    }
    setupKeyboardListener() {
        document.addEventListener("keydown", (e) => {
            // 空格键播放/暂停
            if (e.code === "Space") {
                e.preventDefault(); // 防止页面滚动
                this.setupAudioContext();
                if (this.audio.paused) {
                    this.audio.play();
                } else {
                    this.audio.pause();
                }
            }
        });
    }
    render() {
        const bufferLength = this.analyser.frequencyBinCount;
        let dataArray;
        if (this.isPlaying) {
            // 播放时获取实时数据
            const realtimeData = new Uint8Array(bufferLength);
            this.analyser.getByteFrequencyData(realtimeData);
            // 如果有之前的数据，进行平滑过渡
            if (this.currentDataArray) {
                dataArray = new Uint8Array(bufferLength);
                for (let i = 0; i < bufferLength; i++) {
                    // 平滑过渡：当前值向目标值靠近
                    const diff = realtimeData[i] - this.currentDataArray[i];
                    dataArray[i] =
                        this.currentDataArray[i] + diff * this.riseSpeed;
                }
            } else {
                // 第一次播放，直接使用实时数据
                dataArray = realtimeData;
            }
            this.currentDataArray = dataArray; // 保存当前数据
        } else {
            // 暂停时使用保存的数据并逐渐降低
            if (this.currentDataArray) {
                dataArray = new Uint8Array(this.currentDataArray);
                // 逐渐降低每个频率的值
                for (let i = 0; i < dataArray.length; i++) {
                    dataArray[i] = Math.max(0, dataArray[i] * this.fadeSpeed);
                }
                this.currentDataArray = dataArray;
            } else {
                // 如果没有保存的数据，创建空数组
                dataArray = new Uint8Array(bufferLength);
            }
        }
        this.ctx.clearRect(0, 0, this.canvas.width, this.canvas.height);

        // 根据当前选择的模式进行渲染
        if (this.visualMode === "bars") {
            const barWidth =
                (this.canvas.width / bufferLength) *
                CONFIG.BAR_WIDTH_MULTIPLIER;
            let x = 0;
            for (let i = 0; i < bufferLength; i++) {
                const h =
                    (dataArray[i] / 255) *
                    this.canvas.height *
                    CONFIG.BAR_HEIGHT_MULTIPLIER;
                this.ctx.fillStyle = `hsl(${330 + i * 2}, 75%, 65%)`;
                this.ctx.fillRect(x, this.canvas.height - h, barWidth - 1, h);
                x += barWidth;
            }
        } else if (this.visualMode === "wave") {
            this.ctx.lineWidth = CONFIG.WAVE_LINE_WIDTH;
            const baseAmplitude =
                this.canvas.height * CONFIG.WAVE_BASE_AMPLITUDE;
            const dynamicRange = this.canvas.height * CONFIG.WAVE_DYNAMIC_RANGE;
            // 获取当前时间用于动画
            const time = Date.now() * 0.001;
            // 主波形 - 使用多个正弦波叠加，让波形更加动态
            // 修改：使用彩虹色渐变
            const sliceWidth = this.canvas.width / bufferLength;
            let x = 0;
            for (let i = 0; i < bufferLength; i++) {
                // 使用多个频率的正弦波叠加音频数据
                const audioValue = dataArray[i] / 255.0; // 0-1范围
                // 多个正弦波叠加，不同频率和相位
                const sine1 = Math.sin(i * 0.15 + time * 2) * 0.2;
                const sine2 = Math.sin(i * 0.08 + time * 1.5) * 0.15;
                const sine3 = Math.sin(i * 0.05 + time * 0.8) * 0.1;
                // 混合音频和多个正弦波，让波形更加动态
                const combinedValue =
                    audioValue * 0.6 + (sine1 + sine2 + sine3) * 0.4;
                // 计算y坐标：基础振幅 + 动态范围 * 混合值
                // 添加额外的波动，确保波形不会静止
                const extraWave = Math.sin(i * 0.02 + time * 0.5) * 0.1;
                const y =
                    baseAmplitude + dynamicRange * (combinedValue + extraWave);

                // 设置彩虹色 - 改进彩虹色算法
                const hue = (i / bufferLength) * 360; // 根据位置计算色相
                this.ctx.strokeStyle = `hsl(${hue}, 85%, 60%)`; // 提高饱和度使颜色更鲜艳

                if (i === 0) {
                    this.ctx.beginPath();
                    this.ctx.moveTo(x, y);
                } else {
                    this.ctx.lineTo(x, y);
                }
                x += sliceWidth;
            }
            this.ctx.stroke();
            // 添加镜像波形 - 使用不同的颜色和相位
            x = 0;
            for (let i = 0; i < bufferLength; i++) {
                const audioValue = dataArray[i] / 255.0;
                // 使用不同的正弦波参数，让镜像波形有相位差
                const sine1 = Math.sin(i * 0.12 + time * 1.8) * 0.2;
                const sine2 = Math.sin(i * 0.07 + time * 1.3) * 0.15;
                const sine3 = Math.sin(i * 0.04 + time * 0.7) * 0.1;
                const combinedValue =
                    audioValue * 0.6 + (sine1 + sine2 + sine3) * 0.4;
                // 镜像波形：从底部开始计算，添加相位差
                const extraWave = Math.sin(i * 0.025 + time * 0.6) * 0.1;
                const y =
                    this.canvas.height -
                    (baseAmplitude +
                        dynamicRange * (combinedValue + extraWave));

                // 设置彩虹色 - 与上波形保持一致
                const hue = (i / bufferLength) * 360; // 根据位置计算色相
                this.ctx.strokeStyle = `hsl(${hue}, 85%, 65%)`; // 提高饱和度和亮度

                if (i === 0) {
                    this.ctx.beginPath();
                    this.ctx.moveTo(x, y);
                } else {
                    this.ctx.lineTo(x, y);
                }
                x += sliceWidth;
            }
            this.ctx.stroke();
            // 添加中间填充效果 - 使用渐变填充
            const gradient = this.ctx.createLinearGradient(
                0,
                0,
                0,
                this.canvas.height
            );
            gradient.addColorStop(0, "hsla(330, 75%, 60%, 0.2)");
            gradient.addColorStop(0.5, "hsla(340, 75%, 70%, 0.1)");
            gradient.addColorStop(1, "hsla(330, 75%, 60%, 0.2)");
            this.ctx.fillStyle = gradient;
            this.ctx.beginPath();
            x = 0;
            // 绘制上波形
            for (let i = 0; i < bufferLength; i++) {
                const audioValue = dataArray[i] / 255.0;
                const sine1 = Math.sin(i * 0.15 + time * 2) * 0.2;
                const sine2 = Math.sin(i * 0.08 + time * 1.5) * 0.15;
                const sine3 = Math.sin(i * 0.05 + time * 0.8) * 0.1;
                const combinedValue =
                    audioValue * 0.6 + (sine1 + sine2 + sine3) * 0.4;
                const extraWave = Math.sin(i * 0.02 + time * 0.5) * 0.1;
                const y1 =
                    baseAmplitude + dynamicRange * (combinedValue + extraWave);

                // 设置彩虹色
                const hue = (i / bufferLength) * 360; // 根据位置计算色相
                this.ctx.strokeStyle = `hsla(${hue}, 85%, 60%, 0.2)`; // 提高饱和度

                if (i === 0) {
                    this.ctx.moveTo(x, y1);
                } else {
                    this.ctx.lineTo(x, y1);
                }
                x += sliceWidth;
            }
            // 绘制下波形（反向）
            for (let i = bufferLength - 1; i >= 0; i--) {
                x -= sliceWidth;
                const audioValue = dataArray[i] / 255.0;
                const sine1 = Math.sin(i * 0.12 + time * 1.8) * 0.2;
                const sine2 = Math.sin(i * 0.07 + time * 1.3) * 0.15;
                const sine3 = Math.sin(i * 0.04 + time * 0.7) * 0.1;
                const combinedValue =
                    audioValue * 0.6 + (sine1 + sine2 + sine3) * 0.4;
                const extraWave = Math.sin(i * 0.025 + time * 0.6) * 0.1;
                const y2 =
                    this.canvas.height -
                    (baseAmplitude +
                        dynamicRange * (combinedValue + extraWave));

                // 设置彩虹色
                const hue = (i / bufferLength) * 360; // 根据位置计算色相
                this.ctx.strokeStyle = `hsla(${hue}, 85%, 60%, 0.2)`; // 提高饱和度

                this.ctx.lineTo(x, y2);
            }
            this.ctx.closePath();
            this.ctx.fill();
        } else if (this.visualMode === "circle") {
            const cx = this.canvas.width / 2;
            const cy = this.canvas.height / 2;
            const baseR = Math.min(cx, cy) * CONFIG.CIRCLE_RADIUS_MULTIPLIER;
            const displayCount = bufferLength; // 修改：使用实际的bufferLength而不是固定360

            // 创建渐变色映射
            for (let i = 0; i < displayCount; i++) {
                // 直接使用对应的数据索引
                const dataIndex = i;
                const h =
                    (dataArray[dataIndex] / 255) *
                    baseR *
                    CONFIG.CIRCLE_BAR_HEIGHT_MULTIPLIER;
                const angle = (i / displayCount) * Math.PI * 2;

                const hue = (i / displayCount) * 360;
                this.ctx.strokeStyle = `hsl(${hue}, 75%, 60%)`;
                this.ctx.lineWidth = CONFIG.CIRCLE_LINE_WIDTH;
                this.ctx.beginPath();
                this.ctx.moveTo(
                    cx + Math.cos(angle) * baseR,
                    cy + Math.sin(angle) * baseR
                );
                this.ctx.lineTo(
                    cx + Math.cos(angle) * (baseR + h),
                    cy + Math.sin(angle) * (baseR + h)
                );
                this.ctx.stroke();
            }
        }

        // 只有在播放时或者音频条还没有完全消失时继续渲染
        if (
            this.isPlaying ||
            (this.currentDataArray && Math.max(...this.currentDataArray) > 1)
        ) {
            requestAnimationFrame(() => this.render());
        }
    }
    formatTime(s) {
        const m = Math.floor(s / 60);
        const rs = Math.floor(s % 60);
        return `${m}:${rs < 10 ? "0" + rs : rs}`;
    }
    setInitialButtonState() {
        // 根据保存的visualMode设置对应的按钮状态
        const buttons = document.querySelectorAll("[data-mode]");
        buttons.forEach((btn) => {
            if (btn.dataset.mode === this.visualMode) {
                btn.classList.add("active");
            } else {
                btn.classList.remove("active");
            }
        });
    }
    // 显示音频提示框
    showAudioAlert(title, message) {
        const { audioFormatAlert } = this.elements;
        if (!audioFormatAlert) return;

        const titleEl = audioFormatAlert.querySelector(".alert-text h3");
        const textEl = audioFormatAlert.querySelector(".alert-text p");

        if (titleEl) titleEl.textContent = title;
        if (textEl) textEl.textContent = message;

        audioFormatAlert.classList.add("show");
        setTimeout(() => {
            audioFormatAlert.classList.remove("show");
        }, 5000);
    }
    // 检查URL是否为音频文件
    isAudioUrl(url) {
        if (!url) return false;
        if (url.startsWith("blob:")) return true;

        const lowerUrl = url.toLowerCase();
        return SUPPORTED_AUDIO_EXTENSIONS.some((ext) => lowerUrl.endsWith(ext));
    }

    // 从 URL 中提取文件名
    extractFileNameFromUrl(url) {
        if (!url) return "未知音频";

        try {
            // 使用 URL 对象解析，确保正确处理各种 URL 格式
            const urlObj = new URL(url);

            // 获取路径部分
            let path = urlObj.pathname;

            // 解码路径以处理编码的字符
            path = decodeURIComponent(path);

            // 从路径中提取文件名
            const parts = path.split("/");
            let fileName = parts[parts.length - 1] || "未知音频";

            // 移除查询参数和哈希（虽然 pathname 已经不包含这些，但为了安全）
            fileName = fileName.split(/[?#]/)[0];

            // 如果文件名为空，返回默认值
            if (!fileName) return "未知音频";

            // 限制文件名长度，避免过长
            if (fileName.length > 50) {
                const ext = fileName.split(".").pop() || "";
                const nameWithoutExt = fileName.substring(
                    0,
                    fileName.length - ext.length - 1
                );
                fileName =
                    nameWithoutExt.substring(0, 45) +
                    "..." +
                    (ext ? "." + ext : "");
            }

            return fileName;
        } catch (e) {
            console.error("解析 URL 失败:", e, "URL:", url);
            // 如果 URL 解析失败，尝试简单的字符串处理
            try {
                // 解码整个 URL
                const decodedUrl = decodeURIComponent(url);
                // 按斜杠分割，取最后一部分
                const parts = decodedUrl.split("/");
                let fileName = parts[parts.length - 1] || "未知音频";
                // 移除查询参数和哈希
                fileName = fileName.split(/[?#]/)[0];
                if (fileName) {
                    return fileName.length > 50
                        ? fileName.substring(0, 50)
                        : fileName;
                }
            } catch (e2) {
                console.error("备用解析也失败:", e2);
            }
            return "未知音频";
        }
    }
    // 处理文件夹选择
    handleFolderSelect(files) {
        const audioFiles = [];

        for (let i = 0; i < files.length; i++) {
            const file = files[i];
            const fileName = file.name.toLowerCase();
            const isAudio = SUPPORTED_AUDIO_EXTENSIONS.some((ext) =>
                fileName.endsWith(ext)
            );

            const isTopLevel =
                !file.webkitRelativePath ||
                file.webkitRelativePath.split("/").length <= 2;

            if (isAudio && isTopLevel) {
                audioFiles.push(file);
            }
        }

        if (audioFiles.length === 0) {
            this.showAudioAlert(
                "无音频文件",
                "所选文件夹中没有找到支持的音频文件。"
            );
            return;
        }

        if (audioFiles.length > 0) {
            setTimeout(() => {
                this.showAudioAlert(
                    "文件加载成功",
                    `成功找到 ${audioFiles.length} 个音频文件`
                );
            }, 500);
        }

        audioFiles.sort((a, b) => a.name.localeCompare(b.name));

        this.playlist = audioFiles;
        this.renderPlaylist();
        this.showPlaylist();
        this.savePlaylist();
    }
    // 渲染播放列表
    renderPlaylist() {
        const { playlistContent } = this.elements;
        if (!playlistContent) return;

        if (this.playlist.length === 0) {
            playlistContent.innerHTML = `
                <div class="playlist-empty">
                    <div class="playlist-empty-icon">🎵</div>
                    <div>没有音乐</div>
                </div>
            `;
            return;
        }

        playlistContent.innerHTML = "";
        this.playlist.forEach((file, index) => {
            const item = document.createElement("div");
            item.className = `playlist-item${
                index === this.currentTrackIndex ? " active" : ""
            }`;
            item.innerHTML = `
                <span class="playlist-item-icon">🎵</span>
                <span class="playlist-item-name">${file.name}</span>
            `;
            item.onclick = () => this.playTrack(index);
            playlistContent.appendChild(item);
        });
    }
    // 播放指定曲目
    playTrack(index) {
        if (index < 0 || index >= this.playlist.length) return;

        if (index === this.currentTrackIndex && !this.audio.paused) {
            this.showAudioAlert("正在播放", "该曲目正在播放中");
            return;
        }

        this.currentTrackIndex = index;
        const file = this.playlist[index];
        const objectUrl = URL.createObjectURL(file);

        this.setupAudioContext();
        this.audio.src = objectUrl;
        if (this.elements.trackName) {
            this.elements.trackName.textContent = file.name;
        }

        this.renderPlaylist();
        this.saveCurrentTrackIndex();

        this.audio.play().catch((e) => {
            console.error("播放错误:", e);
            this.showAudioAlert("播放失败", `播放失败：${e.message}`);
        });

        this.audio.onended = () => {
            this.playNextTrack();
        };
    }
    // 播放下一首
    playNextTrack() {
        if (this.playlist.length === 0) return;
        const nextIndex = (this.currentTrackIndex + 1) % this.playlist.length;
        this.playTrack(nextIndex);
    }
    // 显示播放列表
    showPlaylist() {
        const { playlistContainer } = this.elements;
        if (playlistContainer) {
            playlistContainer.style.display = "flex";
        }
    }

    // 隐藏播放列表
    hidePlaylist() {
        const { playlistContainer } = this.elements;
        if (playlistContainer) {
            playlistContainer.style.display = "none";
        }
    }
    // 保存播放列表信息
    savePlaylist() {
        try {
            const playlistData = {
                fileNames: this.playlist.map((file) => file.name),
                timestamp: Date.now(),
            };
            localStorage.setItem(
                STORAGE_KEYS.PLAYLIST,
                JSON.stringify(playlistData)
            );
        } catch (e) {
            console.error("保存播放列表失败:", e);
        }
    }

    // 保存当前播放的曲目索引
    saveCurrentTrackIndex() {
        try {
            localStorage.setItem(
                STORAGE_KEYS.CURRENT_TRACK_INDEX,
                this.currentTrackIndex.toString()
            );
        } catch (e) {
            console.error("保存当前曲目索引失败:", e);
        }
    }
    // 加载保存的播放列表信息
    loadSavedPlaylist() {
        try {
            const savedPlaylist = localStorage.getItem(STORAGE_KEYS.PLAYLIST);
            const savedTrackIndex = localStorage.getItem(
                STORAGE_KEYS.CURRENT_TRACK_INDEX
            );

            if (savedPlaylist) {
                const playlistData = JSON.parse(savedPlaylist);
                const fileNames = playlistData.fileNames;

                if (fileNames && fileNames.length > 0) {
                    const message = `检测到上次有 ${fileNames.length} 个音频文件的播放列表。请重新选择相同的文件夹来恢复播放列表。`;

                    setTimeout(() => {
                        this.showAudioAlert("播放列表提示", message);
                    }, 500);
                }
            }
        } catch (e) {
            console.error("加载保存的播放列表失败:", e);
        }
    }

    setupDragAndResize() {
        const { playlistContainer } = this.elements;
        if (!playlistContainer) return;

        const playlistHeader =
            playlistContainer.querySelector(".playlist-header");
        if (!playlistHeader) return;

        const resizeHandles = document.querySelectorAll(".resize-handle");
        const MIN_WIDTH = 300;
        const MIN_HEIGHT = 200;
        const MARGIN = 10;

        const handleDragStart = (e) => {
            if (e.target.classList.contains("playlist-close")) return;

            this.isDragging = true;
            const clientX =
                e.type === "touchstart" ? e.touches[0].clientX : e.clientX;
            const clientY =
                e.type === "touchstart" ? e.touches[0].clientY : e.clientY;
            this.dragStartX = clientX;
            this.dragStartY = clientY;

            const computedStyle = window.getComputedStyle(playlistContainer);
            this.dragStartLeft = parseFloat(computedStyle.left);
            this.dragStartTop = parseFloat(computedStyle.top);

            e.preventDefault();
        };

        const handleResizeStart = (e) => {
            this.isResizing = true;
            this.resizeDirection = e.currentTarget.dataset.direction;
            const clientX =
                e.type === "touchstart" ? e.touches[0].clientX : e.clientX;
            const clientY =
                e.type === "touchstart" ? e.touches[0].clientY : e.clientY;
            this.dragStartX = clientX;
            this.dragStartY = clientY;

            const computedStyle = window.getComputedStyle(playlistContainer);
            this.dragStartLeft = parseFloat(computedStyle.left);
            this.dragStartTop = parseFloat(computedStyle.top);
            this.dragStartWidth = parseFloat(computedStyle.width);
            this.dragStartHeight = parseFloat(computedStyle.height);

            e.preventDefault();
            e.stopPropagation();
        };

        // 拖拽功能 - 支持鼠标和触摸事件
        playlistHeader.addEventListener("mousedown", handleDragStart);
        playlistHeader.addEventListener("touchstart", handleDragStart);

        // 调整大小功能 - 支持鼠标和触摸事件
        resizeHandles.forEach((handle) => {
            handle.addEventListener("mousedown", handleResizeStart);
            handle.addEventListener("touchstart", handleResizeStart);
        });

        // 移动事件处理函数
        const handleMove = (e) => {
            if (!this.isDragging && !this.isResizing) return;

            // 处理触摸事件
            let clientX, clientY;
            if (e.type === "touchmove") {
                if (this.isDragging || this.isResizing) {
                    e.preventDefault(); // 阻止滚动
                }
                clientX = e.touches[0].clientX;
                clientY = e.touches[0].clientY;
            } else {
                clientX = e.clientX;
                clientY = e.clientY;
            }

            if (this.isDragging) {
                const deltaX = clientX - this.dragStartX;
                const deltaY = clientY - this.dragStartY;

                let newLeft = this.dragStartLeft + deltaX;
                let newTop = this.dragStartTop + deltaY;

                const minLeft = -MARGIN;
                const maxLeft =
                    window.innerWidth - playlistContainer.offsetWidth + MARGIN;
                const minTop = -MARGIN;
                const maxTop =
                    window.innerHeight -
                    playlistContainer.offsetHeight +
                    MARGIN;

                newLeft = Math.max(minLeft, Math.min(newLeft, maxLeft));
                newTop = Math.max(minTop, Math.min(newTop, maxTop));

                playlistContainer.style.left = newLeft + "px";
                playlistContainer.style.top = newTop + "px";
            }

            if (this.isResizing) {
                const deltaX = clientX - this.dragStartX;
                const deltaY = clientY - this.dragStartY;

                let newWidth = this.dragStartWidth;
                let newHeight = this.dragStartHeight;
                let newLeft = this.dragStartLeft;
                let newTop = this.dragStartTop;

                if (this.resizeDirection.includes("e")) {
                    newWidth = Math.max(
                        MIN_WIDTH,
                        this.dragStartWidth + deltaX
                    );
                }
                if (this.resizeDirection.includes("w")) {
                    newWidth = Math.max(
                        MIN_WIDTH,
                        this.dragStartWidth - deltaX
                    );
                    newLeft =
                        this.dragStartLeft + (this.dragStartWidth - newWidth);
                }
                if (this.resizeDirection.includes("s")) {
                    newHeight = Math.max(
                        MIN_HEIGHT,
                        this.dragStartHeight + deltaY
                    );
                }
                if (this.resizeDirection.includes("n")) {
                    newHeight = Math.max(
                        MIN_HEIGHT,
                        this.dragStartHeight - deltaY
                    );
                    newTop =
                        this.dragStartTop + (this.dragStartHeight - newHeight);
                }

                // 修正边界限制逻辑：防止负值并确保不超出窗口
                if (newLeft < 0) {
                    newWidth += newLeft; // 减去超出部分的宽度
                    newLeft = 0;
                }
                if (newTop < 0) {
                    newHeight += newTop; // 减去超出部分的高度
                    newTop = 0;
                }
                if (newLeft + newWidth > window.innerWidth) {
                    newWidth = window.innerWidth - newLeft; // 限制最大宽度
                }
                if (newTop + newHeight > window.innerHeight) {
                    newHeight = window.innerHeight - newTop; // 限制最大高度
                }

                if (newWidth < MIN_WIDTH) {
                    newWidth = MIN_WIDTH;
                }
                if (newHeight < MIN_HEIGHT) {
                    newHeight = MIN_HEIGHT;
                }

                playlistContainer.style.left = newLeft + "px";
                playlistContainer.style.top = newTop + "px";
                playlistContainer.style.width = newWidth + "px";
                playlistContainer.style.height = newHeight + "px";
            }
        };

        // 鼠标移动事件 - 支持触摸事件
        document.addEventListener("mousemove", handleMove);
        document.addEventListener("touchmove", handleMove, {
            passive: false,
        }); // 使用 passive: false 以便调用 preventDefault

        // 结束事件处理函数
        const handleEnd = () => {
            if (this.isDragging || this.isResizing) {
                this.savePlaylistPosition();
            }
            this.isDragging = false;
            this.isResizing = false;
            this.resizeDirection = null;
        };

        // 鼠标释放事件 - 支持触摸事件
        document.addEventListener("mouseup", handleEnd);
        document.addEventListener("touchend", handleEnd);
        document.addEventListener("touchcancel", handleEnd); // 添加 touchcancel 事件处理
    }

    // 保存播放列表位置和大小
    savePlaylistPosition() {
        try {
            const { playlistContainer } = this.elements;
            if (!playlistContainer) return;

            const rect = playlistContainer.getBoundingClientRect();
            const positionData = {
                left: rect.left,
                top: rect.top,
                width: rect.width,
                height: rect.height,
                timestamp: Date.now(),
            };

            localStorage.setItem(
                STORAGE_KEYS.PLAYLIST_POSITION,
                JSON.stringify(positionData)
            );
        } catch (e) {
            console.error("保存播放列表位置失败:", e);
        }
    }

    // 加载播放列表位置和大小
    loadPlaylistPosition() {
        try {
            const { playlistContainer } = this.elements;
            if (!playlistContainer) return;

            const setDefaultPosition = () => {
                const DEFAULT_TOP_MARGIN = 50;
                const DEFAULT_TOP_FACTOR = 4;
                const defaultLeft =
                    (window.innerWidth - playlistContainer.offsetWidth) / 2;
                const defaultTop = Math.max(
                    DEFAULT_TOP_MARGIN,
                    (window.innerHeight - playlistContainer.offsetHeight) /
                        DEFAULT_TOP_FACTOR
                );
                playlistContainer.style.transform = "none";
                playlistContainer.style.left = defaultLeft + "px";
                playlistContainer.style.top = defaultTop + "px";
            };

            const savedPosition = localStorage.getItem(
                STORAGE_KEYS.PLAYLIST_POSITION
            );
            if (!savedPosition) {
                setDefaultPosition();
                return;
            }

            const positionData = JSON.parse(savedPosition);
            const isValidPosition =
                positionData.left >= 0 &&
                positionData.top >= 0 &&
                positionData.left + positionData.width <= window.innerWidth &&
                positionData.top + positionData.height <= window.innerHeight;

            if (isValidPosition) {
                // 保存当前的display状态
                const currentDisplay = playlistContainer.style.display || "";

                // 强制覆盖CSS样式，使用内联样式
                playlistContainer.style.cssText = `
                    transform: none;
                    left: ${positionData.left}px !important;
                    top: ${positionData.top}px !important;
                    width: ${positionData.width}px !important;
                    height: ${positionData.height}px !important;
                    display: ${currentDisplay};
                `;
            } else {
                setDefaultPosition();
            }
        } catch (e) {
            console.error("加载播放列表位置失败:", e);
            const { playlistContainer } = this.elements;
            if (playlistContainer) {
                const DEFAULT_TOP_MARGIN = 50;
                const DEFAULT_TOP_FACTOR = 4;
                const defaultLeft =
                    (window.innerWidth - playlistContainer.offsetWidth) / 2;
                const defaultTop = Math.max(
                    DEFAULT_TOP_MARGIN,
                    (window.innerHeight - playlistContainer.offsetHeight) /
                        DEFAULT_TOP_FACTOR
                );
                playlistContainer.style.transform = "none";
                playlistContainer.style.left = defaultLeft + "px";
                playlistContainer.style.top = defaultTop + "px";
            }
        }
    }

    // 更新进度圆点位置
    updateProgressDotPosition() {
        const { progressBar } = this.elements;
        const dot = progressBar.querySelector(".progress-dot");
        if (dot && !isNaN(this.audio.duration) && this.audio.duration > 0) {
            const percent = this.audio.currentTime / this.audio.duration;
            dot.style.left = `calc(${percent * 100}% - 6px)`;
        }
    }
}

// ============================================================================
// 全局工具函数
// ============================================================================

// 初始化
window.onload = () => {
    window.audioVisualizer = new AudioVisualizer();
};

// 切换播放列表显示
window.togglePlaylist = () => {
    const playlistContainer = document.getElementById("playlistContainer");
    const playlistOverlay = document.getElementById("playlistOverlay");
    if (!playlistContainer || !playlistOverlay) return;

    const isHidden =
        playlistContainer.style.display === "none" ||
        playlistContainer.style.display === "";
    playlistContainer.style.display = isHidden ? "flex" : "none";
    playlistOverlay.style.display = isHidden ? "block" : "none";

    // 添加/移除show类来控制动画
    if (isHidden) {
        setTimeout(() => playlistOverlay.classList.add("show"), 10);
    } else {
        playlistOverlay.classList.remove("show");
    }
};

// 隐藏音频提示框
window.hideAudioAlert = () => {
    const audioFormatAlert = document.getElementById("audioFormatAlert");
    if (audioFormatAlert) {
        audioFormatAlert.classList.remove("show");
    }
};

// 初始化事件监听器
document.addEventListener("DOMContentLoaded", () => {
    // URL输入按钮
    const urlBtn = document.getElementById("urlInputBtn");
    if (urlBtn) {
        urlBtn.onclick = () => {
            const urlInput = document.getElementById("urlInput");
            const url = urlInput?.value.trim();
            if (!url) {
                window.audioVisualizer?.showAudioAlert(
                    "输入错误",
                    "请输入音频链接地址"
                );
                return;
            }
            if (window.audioVisualizer?.isAudioUrl(url)) {
                window.audioVisualizer.loadAudio(url, "远程音频文件");
            } else {
                window.audioVisualizer?.showAudioAlert(
                    "格式错误",
                    "链接不是有效的音频格式。请使用 .mp3, .wav, .ogg, .m4a 等音频文件链接。"
                );
            }
        };
    }

    // 文件输入
    const fileInput = document.getElementById("audioFile");
    if (fileInput) {
        fileInput.onchange = (e) => {
            const file = e.target.files[0];
            if (!file) return;

            const testAudio = new Audio();
            const objectUrl = URL.createObjectURL(file);
            testAudio.src = objectUrl;

            testAudio.oncanplay = () => {
                if (window.audioVisualizer) {
                    window.audioVisualizer.loadAudio(objectUrl, file.name);
                }
            };

            testAudio.onerror = () => {
                URL.revokeObjectURL(objectUrl);
                window.audioVisualizer?.showAudioAlert(
                    "格式不支持",
                    `"${file.name}" 无法播放，格式可能不被支持。`
                );
            };

            testAudio.load();
        };

        // 拖拽支持
        const dropZone = document.body;
        dropZone.ondragover = (e) => {
            e.preventDefault();
            dropZone.style.backgroundColor = "rgba(255, 182, 193, 0.1)";
        };

        dropZone.ondragleave = (e) => {
            e.preventDefault();
            dropZone.style.backgroundColor = "";
        };

        dropZone.ondrop = (e) => {
            e.preventDefault();
            dropZone.style.backgroundColor = "";
            const files = e.dataTransfer.files;
            if (files.length > 0) {
                const file = files[0];
                const objectUrl = URL.createObjectURL(file);
                if (window.audioVisualizer?.isAudioUrl(objectUrl)) {
                    window.audioVisualizer.loadAudio(objectUrl, file.name);
                }
            }
        };
    }

    // URL输入回车事件
    const urlInput = document.getElementById("urlInput");
    if (urlInput) {
        urlInput.addEventListener("keypress", (e) => {
            if (e.key === "Enter" && urlBtn) {
                urlBtn.click();
            }
        });
    }

    // 文件夹选择
    const folderInput = document.getElementById("folderInput");
    if (folderInput) {
        folderInput.onchange = (e) => {
            const files = e.target.files;
            if (files.length > 0 && window.audioVisualizer) {
                window.audioVisualizer.handleFolderSelect(files);
            }
        };
    }

    // 播放列表遮罩层点击关闭
    const playlistOverlay = document.getElementById("playlistOverlay");
    if (playlistOverlay) {
        playlistOverlay.onclick = () => {
            togglePlaylist();
        };
    }
});
</script>

<style scoped>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    -webkit-tap-highlight-color: transparent;
}

:root {
    --primary-color: #ff69b4;
    --secondary-color: #ffb6c1;
    --text-color: #8b4513;
    --glass-bg: rgba(255, 255, 255, 0.85);
    --glass-border: rgba(255, 182, 193, 0.3);
}

body {
    font-family: -apple-system, system-ui, sans-serif;
    background: linear-gradient(135deg, #ffb6c1 0%, #ffc0cb 50%, #ffe4e1 100%);
    height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--text-color);
    overflow: hidden;
    padding: 10px;
}

.container {
    width: 100%;
    max-width: 800px;
    height: 98vh;
    background: var(--glass-bg);
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
    /* Safari支持 */
    border-radius: 20px;
    padding: 15px;
    display: flex;
    flex-direction: column;
    box-shadow: 0 10px 40px rgba(255, 182, 193, 0.3);
}

h1 {
    text-align: center;
    margin-bottom: 10px;
    font-size: clamp(1rem, 4vw, 1.4rem);
    background: linear-gradient(
        135deg,
        var(--primary-color),
        var(--secondary-color)
    );
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
}

.visualizer-container {
    position: relative;
    flex: 1;
    background: rgba(255, 240, 245, 0.5);
    border-radius: 15px;
    overflow: hidden;
    margin-bottom: 10px;
}

#visualizer {
    width: 100%;
    height: 100%;
    display: block;
}

.controls {
    flex-shrink: 0;
    background: rgba(255, 240, 245, 0.5);
    border-radius: 15px;
    padding: 12px;
}

/* 动态控制输入框显示 */
#url-zone {
    display: none;
    /* 默认隐藏 */
    gap: 8px;
    margin-bottom: 8px;
}

.url-input {
    flex: 1;
    padding: 8px 12px;
    border: 2px solid var(--glass-border);
    border-radius: 20px;
    font-size: 13px;
    outline: none;
}

.btn-main {
    padding: 6px 15px;
    background: var(--primary-color);
    color: white;
    border-radius: 20px;
    border: none;
    cursor: pointer;
    font-size: 12px;
    white-space: nowrap;
    transition: opacity 0.2s;
}

.btn-main:active {
    opacity: 0.8;
}

.btn-main:focus {
    outline: 2px solid var(--primary-color);
    outline-offset: 2px;
}

.track-info {
    text-align: center;
    margin-bottom: 8px;
}

.track-name {
    font-size: 0.9rem;
    font-weight: bold;
    color: var(--primary-color);
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

.player-controls {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 20px;
    margin-bottom: 8px;
}

.control-btn {
    width: 38px;
    height: 38px;
    border-radius: 50%;
    border: none;
    background: white;
    color: var(--primary-color);
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 16px;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
}

.control-btn:focus {
    outline: 2px solid var(--primary-color);
    outline-offset: 2px;
}

.play-pause {
    width: 48px;
    height: 48px;
    background: var(--primary-color);
    border-radius: 50%;
    border: none;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
    transition: all 0.2s ease;
    /* 添加以下两行确保移动端显示为完美圆形 */
    overflow: hidden;
    -webkit-transform: translateZ(0);
    /* 确保按钮在移动端可以点击 */
    -webkit-appearance: none;
    appearance: none;
    touch-action: manipulation;
    /* 提高移动端触控性能 */
}

.play-pause:hover {
    transform: scale(1.05);
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
}

.play-pause:active {
    transform: scale(0.95);
}

.play-pause:focus {
    outline: 2px solid var(--primary-color);
    outline-offset: 2px;
    transform: scale(1.05);
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
}

/* 播放图标 - CSS绘制 */
.play-icon {
    width: 0;
    height: 0;
    border-left: 16px solid white;
    border-top: 10px solid transparent;
    border-bottom: 10px solid transparent;
    margin-left: 3px;
    display: none;
}

/* 暂停图标 - CSS绘制 */
.pause-icon {
    display: none;
    position: relative;
    width: 16px;
    height: 20px;
}

.pause-icon::before,
.pause-icon::after {
    content: "";
    position: absolute;
    width: 5px;
    height: 20px;
    background: white;
    top: 0;
}

.pause-icon::before {
    left: 0;
}

.pause-icon::after {
    right: 0;
}

/* 控制图标显示状态 */
.play-pause.playing .play-icon {
    display: none;
}

.play-pause.playing .pause-icon {
    display: block;
}

.play-pause.paused .play-icon {
    display: block;
}

.play-pause.paused .pause-icon {
    display: none;
}

.progress-container {
    margin: 8px 0;
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 11px;
}

.progress-bar {
    flex: 1;
    height: 5px;
    background: rgba(255, 182, 193, 0.3);
    border-radius: 3px;
    cursor: pointer;
    position: relative;
}

.progress {
    height: 100%;
    background: var(--primary-color);
    width: 0%;
    border-radius: 3px;
}

/* 新增：进度条悬浮圆点样式 - 添加过渡效果 */
.progress-dot {
    position: absolute;
    top: 50%;
    left: 0;
    transform: translateY(-50%);
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background: var(--primary-color);
    box-shadow: 0 0 5px rgba(255, 105, 180, 0.5);
    z-index: 10;
    pointer-events: none;
    /* 防止圆点影响点击事件 */
    transition: all 0.2s ease;
    opacity: 0;
    /* 初始状态为透明 */
    transform: translateY(-50%) scale(0);
    /* 初始状态为缩放0 */
}

.progress-bar:hover .progress-dot {
    opacity: 1;
    /* 悬停时显示 */
    transform: translateY(-50%) scale(1);
    /* 悬停时正常大小 */
}

.progress-bar:not(:hover) .progress-dot {
    opacity: 0;
    /* 非悬停时隐藏 */
    transform: translateY(-50%) scale(0);
    /* 非悬停时缩放为0 */
}

/* 当圆点存在时的过渡效果 */
.progress-dot {
    transition: opacity 0.3s ease 0.1s, transform 0.3s ease 0.1s;
}

.bottom-settings {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 15px;
    margin-top: 5px;
}

.setting-group {
    display: flex;
    gap: 5px;
}

.setting-btn {
    padding: 4px 10px;
    font-size: 11px;
    border: 1px solid var(--glass-border);
    background: white;
    border-radius: 10px;
    cursor: pointer;
}

.setting-btn.active {
    background: var(--primary-color);
    color: white;
}

.setting-btn:focus {
    outline: 2px solid var(--primary-color);
    outline-offset: 2px;
}

/* 音量条容器：防止溢出 */
.volume-box {
    display: flex;
    align-items: center;
    gap: 8px;
    width: 120px;
    max-width: 30%;
    /* 限制占比防止移动端挤出线 */
}

#volumeRange {
    width: 100%;
    cursor: pointer;
    accent-color: var(--primary-color);
    height: 4px;
}

/* 引导图层 */
#interaction-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(255, 255, 255, 0.7);
    backdrop-filter: blur(8px);
    -webkit-backdrop-filter: blur(8px);
    /* Safari支持 */
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    z-index: 9999;
    cursor: pointer;
    color: var(--primary-color);
}

/* 樱花旋转动画 */
.sakura-rotate {
    animation: rotate 3s linear infinite;
    display: inline-block;
    transform-origin: center center;
}

@keyframes rotate {
    from {
        transform: rotate(0deg);
    }

    to {
        transform: rotate(360deg);
    }
}

@media (max-width: 768px) {
    .container {
        padding: 12px;
        height: 98vh;
    }

    .volume-box {
        width: 80px;
    }

    /* 修复：增大播放/暂停按钮尺寸，确保移动端可见 */
    .play-pause {
        width: 56px;
        height: 56px;
        min-width: 56px;
        /* 新增：确保按钮不会被压缩 */
        min-height: 56px;
    }

    /* 修复：确保按钮容器有足够的高度，防止按钮被裁剪 */
    .player-controls {
        min-height: 60px;
        margin-bottom: 12px;
        flex-wrap: wrap;
        /* 新增：允许按钮换行 */
        gap: 10px;
        /* 新增：减小间距以适应移动端 */
        padding: 5px 0;
        /* 新增：添加内边距 */
    }

    /* 新增：移动端调整按钮尺寸 */
    .player-controls .btn-main {
        padding: 6px 12px;
        font-size: 11px;
    }

    /* 新增：确保播放按钮始终在移动端可见 */
    .control-btn.play-pause {
        position: relative;
        z-index: 10;
        /* 提高层级 */
        background: var(--primary-color) !important;
        /* 确保背景色覆盖 */
        box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15) !important;
        display: flex !important;
        /* 强制显示 */
        visibility: visible !important;
        /* 强制可见 */
        opacity: 1 !important;
        /* 强制不透明 */
    }

    /* 新增：确保播放按钮不会被其他元素重叠 */
    #playPauseBtn {
        display: flex !important;
        visibility: visible !important;
        opacity: 1 !important;
        position: relative !important;
        z-index: 100 !important;
    }

    /* 新增：在竖屏时调整布局 */
    @media (max-width: 480px) {
        .player-controls {
            gap: 8px;
        }

        .play-pause {
            width: 52px;
            height: 52px;
            min-width: 52px;
            min-height: 52px;
        }

        .player-controls .btn-main {
            font-size: 10px;
            padding: 5px 10px;
        }

        /* 确保播放按钮不会被其他元素覆盖 */
        .control-btn.play-pause {
            order: -1;
            /* 确保播放按钮在最前面 */
            margin: 0 auto 8px !important;
            /* 居中并添加底部间距 */
            width: 52px !important;
            height: 52px !important;
            flex-shrink: 0;
            /* 防止按钮被压缩 */
        }

        /* 确保播放图标在移动端可见 */
        .play-pause .play-icon {
            border-left: 14px solid white;
            border-top: 9px solid transparent;
            border-bottom: 9px solid transparent;
        }

        .play-pause .pause-icon {
            width: 14px;
            height: 18px;
        }

        .pause-icon::before,
        .pause-icon::after {
            width: 4px;
            height: 18px;
        }
    }

    /* 横屏适配 */
    @media (min-width: 481px) and (max-height: 600px) and (orientation: landscape) {
        .player-controls {
            min-height: 50px;
            margin-bottom: 8px;
        }

        .play-pause {
            width: 48px;
            height: 48px;
            min-width: 48px;
            min-height: 48px;
        }
    }
}

/* 音频格式提示框样式 */
.audio-alert {
    position: fixed;
    top: 20px;
    right: 20px;
    z-index: 10000;
    max-width: 400px;
    width: calc(100% - 40px);
    opacity: 0;
    transform: translateX(100%);
    transition: all 0.5s cubic-bezier(0.68, -0.55, 0.27, 1.55);
    pointer-events: none;
}

.audio-alert.show {
    opacity: 1;
    transform: translateX(0);
    pointer-events: auto;
}

.alert-content {
    background: linear-gradient(
        135deg,
        rgba(255, 255, 255, 0.95),
        rgba(255, 240, 245, 0.95)
    );
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    /* Safari支持 */
    border-radius: 20px;
    padding: 20px;
    box-shadow: 0 10px 30px rgba(255, 105, 180, 0.2);
    border: 2px solid rgba(255, 182, 193, 0.3);
    display: flex;
    align-items: flex-start;
    gap: 15px;
    position: relative;
    overflow: hidden;
}

.alert-content::before {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 4px;
    background: linear-gradient(
        90deg,
        var(--primary-color),
        var(--secondary-color)
    );
    border-radius: 20px 20px 0 0;
}

.alert-icon {
    font-size: 32px;
    animation: bounce 2s infinite;
    flex-shrink: 0;
}

@keyframes bounce {
    0%,
    100% {
        transform: translateY(0);
    }

    50% {
        transform: translateY(-5px);
    }
}

.alert-text {
    flex: 1;
}

.alert-text h3 {
    color: var(--primary-color);
    margin: 0 0 8px 0;
    font-size: 1.1rem;
    font-weight: bold;
}

.alert-text p {
    color: var(--text-color);
    margin: 0;
    font-size: 0.9rem;
    line-height: 1.4;
}

.alert-close {
    position: absolute;
    top: 10px;
    right: 10px;
    width: 28px;
    height: 28px;
    border-radius: 50%;
    background: rgba(255, 182, 193, 0.2);
    border: none;
    color: var(--primary-color);
    font-size: 20px;
    line-height: 1;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.2s;
    flex-shrink: 0;
}

.alert-close:hover {
    background: rgba(255, 105, 180, 0.3);
    transform: scale(1.1);
}

.alert-close:active {
    transform: scale(0.95);
}

.alert-close:focus {
    outline: 2px solid var(--primary-color);
    outline-offset: 2px;
}

/* 移动端适配 */
@media (max-width: 768px) {
    .audio-alert {
        top: 10px;
        right: 10px;
        left: 10px;
        width: auto;
        max-width: none;
    }

    .alert-content {
        padding: 15px;
        gap: 12px;
    }

    .alert-icon {
        font-size: 28px;
    }

    .alert-text h3 {
        font-size: 1rem;
    }

    .alert-text p {
        font-size: 0.85rem;
    }

    /* 更小的屏幕 */
    @media (max-width: 480px) {
        .alert-content {
            padding: 12px;
            gap: 10px;
        }

        .alert-icon {
            font-size: 24px;
        }

        .alert-text h3 {
            font-size: 0.9rem;
        }

        .alert-text p {
            font-size: 0.8rem;
        }
    }

    /* 横屏优化 */
    @media (min-width: 481px) and (max-height: 600px) and (orientation: landscape) {
        .audio-alert {
            top: 5px;
            left: 5px;
            right: 5px;
        }
    }
}

/* 播放列表样式 */
.playlist-container {
    position: fixed;
    width: 90%;
    max-width: 500px;
    max-height: 70vh;
    min-width: 300px;
    min-height: 200px;
    background: linear-gradient(
        135deg,
        rgba(255, 182, 193, 0.95) 0%,
        rgba(255, 240, 245, 0.95) 100%
    );
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    /* Safari支持 */
    border-radius: 20px;
    box-shadow: 0 10px 40px rgba(255, 105, 180, 0.3);
    border: 2px solid rgba(255, 182, 193, 0.3);
    display: flex;
    flex-direction: column;
    z-index: 1000;
    overflow: hidden;
    resize: both;
}

/* 拖拽手柄 */
.playlist-header {
    cursor: move;
    user-select: none;
    -webkit-user-select: none;
}

/* 调整大小手柄 */
.resize-handle {
    position: absolute;
    background: transparent;
    z-index: 1001;
}

.resize-handle-n {
    top: 0;
    left: 10px;
    right: 10px;
    height: 5px;
    cursor: n-resize;
}

.resize-handle-s {
    bottom: 0;
    left: 10px;
    right: 10px;
    height: 5px;
    cursor: s-resize;
}

.resize-handle-e {
    right: 0;
    top: 10px;
    bottom: 10px;
    width: 5px;
    cursor: e-resize;
}

.resize-handle-w {
    left: 0;
    top: 10px;
    bottom: 10px;
    width: 5px;
    cursor: w-resize;
}

.resize-handle-ne {
    top: 0;
    right: 0;
    width: 10px;
    height: 10px;
    cursor: ne-resize;
}

.resize-handle-nw {
    top: 0;
    left: 0;
    width: 10px;
    height: 10px;
    cursor: nw-resize;
}

.resize-handle-se {
    bottom: 0;
    right: 0;
    width: 10px;
    height: 10px;
    cursor: se-resize;
}

.resize-handle-sw {
    bottom: 0;
    left: 0;
    width: 10px;
    height: 10px;
    cursor: sw-resize;
}

/* 移动端适配 */
@media (max-width: 768px) {
    .playlist-container {
        top: 5%;
        left: 5%;
        transform: none;
        width: 90%;
        max-width: none;
        max-height: 80vh;
        border-radius: 15px;
    }

    .playlist-header {
        padding: 12px 15px;
        font-size: 14px;
    }

    .playlist-item {
        padding: 10px 12px;
        font-size: 13px;
    }

    .playlist-close {
        font-size: 20px;
        width: 28px;
        height: 28px;
    }

    /* 更小的屏幕 */
    @media (max-width: 480px) {
        .playlist-container {
            top: 3%;
            width: 98%;
            max-height: 75vh;
        }

        .playlist-header {
            padding: 10px 12px;
            font-size: 13px;
        }

        .playlist-item {
            padding: 8px 10px;
            font-size: 12px;
        }

        .playlist-close {
            font-size: 18px;
            width: 24px;
            height: 24px;
        }
    }

    /* 横屏优化 */
    @media (min-width: 481px) and (max-height: 600px) and (orientation: landscape) {
        .playlist-container {
            top: 2%;
            max-height: 70vh;
        }
    }
}

/* 平板端适配 */
@media (min-width: 769px) and (max-width: 1024px) {
    .playlist-container {
        top: 8%;
        width: 85%;
        max-width: 600px;
    }
}

/* PC端大屏幕适配 */
@media (min-width: 1921px) {
    .playlist-container {
        max-width: 600px;
        max-height: 75vh;
    }
}

.playlist-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px 20px;
    background: linear-gradient(135deg, #ff69b4 0%, #ffb6c1 100%);
    color: white;
    font-weight: bold;
    font-size: 1rem;
}

.playlist-close {
    width: 28px;
    height: 28px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.3);
    border: none;
    color: white;
    font-size: 20px;
    line-height: 1;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.2s;
}

.playlist-close:hover {
    background: rgba(255, 255, 255, 0.5);
    transform: scale(1.1);
}

.playlist-close:active {
    transform: scale(0.95);
}

.playlist-close:focus {
    outline: 2px solid var(--primary-color);
    outline-offset: 2px;
}

.playlist-content {
    flex: 1;
    overflow-y: auto;
    padding: 10px;
}

.playlist-item {
    padding: 12px 15px;
    margin-bottom: 8px;
    background: rgba(255, 255, 255, 0.7);
    border-radius: 12px;
    cursor: pointer;
    transition: all 0.2s;
    display: flex;
    align-items: center;
    gap: 10px;
    border: 1px solid transparent;
}

.playlist-item:hover {
    background: rgba(255, 182, 193, 0.2);
    border-color: var(--glass-border);
    transform: translateX(5px);
}

.playlist-item.active {
    background: linear-gradient(
        135deg,
        rgba(255, 105, 180, 0.2) 0%,
        rgba(255, 182, 193, 0.3) 100%
    );
    border-color: rgba(255, 105, 180, 0.5);
    box-shadow: 0 2px 8px rgba(255, 105, 180, 0.2);
}

.playlist-item-icon {
    font-size: 1.2rem;
    flex-shrink: 0;
}

.playlist-item-name {
    flex: 1;
    font-size: 0.9rem;
    color: var(--text-color);
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

.playlist-item.active .playlist-item-name {
    color: var(--primary-color);
    font-weight: bold;
}

.playlist-empty {
    text-align: center;
    padding: 40px 20px;
    color: var(--text-color);
    opacity: 0.7;
}

.playlist-empty-icon {
    font-size: 3rem;
    margin-bottom: 10px;
}

/* 播放列表滚动条样式 */
.playlist-content::-webkit-scrollbar {
    width: 6px;
}

.playlist-content::-webkit-scrollbar-track {
    background: rgba(255, 182, 193, 0.1);
    border-radius: 3px;
}

.playlist-content::-webkit-scrollbar-thumb {
    background: var(--primary-color);
    border-radius: 3px;
}

.playlist-content::-webkit-scrollbar-thumb:hover {
    background: var(--secondary-color);
}

/* 播放列表遮罩层样式 */
.playlist-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.15);
    backdrop-filter: blur(5px);
    -webkit-backdrop-filter: blur(5px);
    z-index: 999;
    opacity: 0;
    transition: opacity 0.3s ease;
}

.playlist-overlay.show {
    opacity: 1;
}

/* 移动端适配 */
@media (max-width: 768px) {
    .playlist-container {
        width: 95%;
        max-height: 75vh;
        border-radius: 15px;
    }

    .playlist-header {
        padding: 12px 15px;
        font-size: 0.9rem;
    }

    .playlist-item {
        padding: 10px 12px;
    }

    .playlist-item-name {
        font-size: 0.85rem;
    }

    /* 更小的屏幕 */
    @media (max-width: 480px) {
        .playlist-container {
            width: 98%;
            max-height: 70vh;
        }

        .playlist-header {
            padding: 10px 12px;
            font-size: 0.85rem;
        }

        .playlist-item {
            padding: 8px 10px;
        }

        .playlist-item-name {
            font-size: 0.8rem;
        }
    }

    /* 横屏优化 */
    @media (min-width: 481px) and (max-height: 600px) and (orientation: landscape) {
        .playlist-container {
            max-height: 65vh;
        }
    }
}
</style>
