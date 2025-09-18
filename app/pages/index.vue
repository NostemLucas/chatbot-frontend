<template>
  <div class="min-h-screen bg-gray-50 dark:bg-gray-900 p-4">
    <div class="max-w-4xl mx-auto">
      <!-- Header -->
      <div class="mb-8">
        <h1 class="text-3xl font-bold text-gray-900 dark:text-white mb-2">
          App con WebSockets y Micrófono
        </h1>
        <p class="text-gray-600 dark:text-gray-400">
          Conecta, habla y recibe notificaciones en tiempo real
        </p>
      </div>

      <!-- Estado de conexión -->
      <UCard class="mb-6">
        <template #header>
          <div class="flex items-center justify-between">
            <h2 class="text-lg font-semibold">Estado de Conexión</h2>
            <UBadge :color="isConnected ? 'success' : 'error'" variant="subtle">
              {{ isConnected ? "Conectado" : "Desconectado" }}
            </UBadge>
          </div>
        </template>

        <div class="space-y-3">
          <UButton
            @click="connectWebSocket"
            :disabled="isConnected"
            color="success"
            icon="i-heroicons-wifi"
          >
            Conectar WebSocket
          </UButton>

          <UButton
            @click="disconnectWebSocket"
            :disabled="!isConnected"
            color="error"
            variant="outline"
            icon="i-heroicons-wifi-slash"
          >
            Desconectar
          </UButton>
        </div>
      </UCard>

      <!-- Control de Micrófono -->
      <UCard class="mb-6">
        <template #header>
          <div class="flex items-center justify-between">
            <h2 class="text-lg font-semibold">Control de Micrófono</h2>
            <UBadge :color="isRecording ? 'error' : 'info'" variant="subtle">
              {{ isRecording ? "Grabando" : "Inactivo" }}
            </UBadge>
          </div>
        </template>

        <div class="space-y-4">
          <div class="flex gap-3">
            <UButton
              @click="startRecording"
              :disabled="isRecording || !micPermission"
              color="error"
              icon="i-heroicons-microphone"
            >
              Iniciar Grabación
            </UButton>

            <UButton
              @click="stopRecording"
              :disabled="!isRecording"
              color="info"
              variant="outline"
              icon="i-heroicons-stop"
            >
              Detener
            </UButton>

            <UButton
              :disabled="micPermission"
              icon="i-heroicons-shield-check"
              variant="outline"
              color="info"
              @click="requestMicPermission"
            >
              Solicitar Permisos
            </UButton>
          </div>

          <!-- Visualizador de audio -->
          <div
            v-if="isRecording"
            class="bg-gray-100 dark:bg-gray-800 rounded-lg p-4"
          >
            <div class="flex items-center space-x-2">
              <div class="flex space-x-1">
                <div
                  v-for="i in 20"
                  :key="i"
                  class="w-1 bg-red-500 rounded-full animate-pulse"
                  :style="{ height: `${Math.random() * 40 + 10}px` }"
                ></div>
              </div>
              <span class="text-sm text-gray-600 dark:text-gray-400">
                Grabando... {{ recordingTime }}s
              </span>
            </div>
          </div>
        </div>
      </UCard>

      <!-- Mensajes WebSocket -->
      <UCard class="mb-6">
        <template #header>
          <div class="flex items-center justify-between">
            <h2 class="text-lg font-semibold">Mensajes WebSocket</h2>
            <UButton
              size="sm"
              color="info"
              @click="clearMessages"
              variant="ghost"
              icon="i-heroicons-trash"
            >
              Limpiar
            </UButton>
          </div>
        </template>

        <div class="space-y-3">
          <div class="flex gap-2">
            <UInput
              v-model="newMessage"
              placeholder="Escribe un mensaje..."
              @keyup.enter="sendMessage"
              class="flex-1"
            />
            <UButton
              @click="sendMessage"
              :disabled="!isConnected || !newMessage.trim()"
              icon="i-heroicons-paper-airplane"
            >
              Enviar
            </UButton>
          </div>

          <div
            class="max-h-64 overflow-y-auto space-y-2"
            ref="messagesContainer"
          >
            <div
              v-for="(message, index) in messages"
              :key="index"
              class="p-3 rounded-lg"
              :class="
                message.type === 'sent'
                  ? 'bg-blue-100 dark:bg-blue-900/30 ml-12'
                  : 'bg-gray-100 dark:bg-gray-800 mr-12'
              "
            >
              <div class="flex justify-between items-start">
                <p class="text-sm">{{ message.text }}</p>
                <span class="text-xs text-gray-500 ml-2">
                  {{ formatTime(message.timestamp) }}
                </span>
              </div>
            </div>

            <div
              v-if="messages.length === 0"
              class="text-center text-gray-500 py-8"
            >
              No hay mensajes aún
            </div>
          </div>
        </div>
      </UCard>

      <!-- Avisos/Notificaciones -->
      <UCard>
        <template #header>
          <h2 class="text-lg font-semibold">Avisos del Sistema</h2>
        </template>

        <div class="space-y-3">
          <UButton
            @click="showTestNotification"
            color="info"
            variant="outline"
            icon="i-heroicons-bell"
          >
            Mostrar Aviso de Prueba
          </UButton>

          <div class="space-y-2">
            <h3 class="font-medium text-sm text-gray-700 dark:text-gray-300">
              Últimos avisos:
            </h3>
            <div
              v-for="(notification, index) in notifications"
              :key="index"
              class="p-3 rounded-lg border-l-4"
              :class="getNotificationClass(notification.type)"
            >
              <p class="text-sm font-medium">{{ notification.title }}</p>
              <p class="text-xs text-gray-600 dark:text-gray-400">
                {{ notification.message }}
              </p>
              <p class="text-xs text-gray-500 mt-1">
                {{ formatTime(notification.timestamp) }}
              </p>
            </div>
          </div>
        </div>
      </UCard>
    </div>
  </div>
</template>

<script setup lang="ts">
// Interfaces
interface Message {
  text: string;
  type: "sent" | "received";
  timestamp: Date;
}

interface Notification {
  type: "info" | "success" | "warning" | "error";
  title: string;
  message: string;
  timestamp: Date;
}

// Composables
const toast = useToast();

// Estados reactivos
const isConnected = ref<boolean>(false);
const isRecording = ref<boolean>(false);
const micPermission = ref<boolean>(false);
const recordingTime = ref<number>(0);
const newMessage = ref<string>("");
const messages = ref<Message[]>([]);
const notifications = ref<Notification[]>([]);
const messagesContainer = ref<HTMLElement>();

// Variables para WebSocket y audio
let socket: WebSocket | null = null;
let mediaRecorder: MediaRecorder | null = null;
let audioStream: MediaStream | null = null;
let recordingInterval: number | null = null;

// Meta de la página
useHead({
  title: "App WebSocket + Micrófono",
  meta: [
    {
      name: "description",
      content: "Aplicación con WebSockets y control de micrófono",
    },
  ],
});

// Funciones WebSocket
const connectWebSocket = (): void => {
  try {
    socket = new WebSocket("wss://echo.websocket.org");

    socket.onopen = () => {
      isConnected.value = true;
      addNotification(
        "success",
        "Conexión establecida",
        "WebSocket conectado correctamente"
      );
      toast.add({
        title: "Conectado",
        description: "WebSocket conectado correctamente",
        color: "success",
      });
    };

    socket.onmessage = (event: MessageEvent) => {
      messages.value.push({
        text: event.data as string,
        type: "received",
        timestamp: new Date(),
      });
      scrollToBottom();
    };

    socket.onclose = () => {
      isConnected.value = false;
      addNotification("warning", "Conexión cerrada", "WebSocket desconectado");
      toast.add({
        title: "Desconectado",
        description: "WebSocket desconectado",
        color: "warning",
      });
    };

    socket.onerror = (error: Event) => {
      console.error("WebSocket error:", error);
      addNotification(
        "error",
        "Error de conexión",
        "No se pudo conectar al WebSocket"
      );
      toast.add({
        title: "Error",
        description: "Error en la conexión WebSocket",
        color: "error",
      });
    };
  } catch (error) {
    console.error("Error connecting:", error);
    addNotification("error", "Error", "No se pudo establecer la conexión");
  }
};

const disconnectWebSocket = (): void => {
  if (socket) {
    socket.close();
    socket = null;
  }
};

const sendMessage = (): void => {
  const messageText = newMessage.value.trim();
  if (socket && isConnected.value && messageText) {
    socket.send(messageText);
    messages.value.push({
      text: messageText,
      type: "sent",
      timestamp: new Date(),
    });
    newMessage.value = "";
    scrollToBottom();
  }
};

const clearMessages = (): void => {
  messages.value = [];
};

const scrollToBottom = (): void => {
  nextTick(() => {
    if (messagesContainer.value) {
      messagesContainer.value.scrollTop = messagesContainer.value.scrollHeight;
    }
  });
};

// Funciones de micrófono
const requestMicPermission = async (): Promise<void> => {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
    micPermission.value = true;
    stream.getTracks().forEach((track) => track.stop());
    addNotification(
      "success",
      "Permisos concedidos",
      "Micrófono habilitado correctamente"
    );
    toast.add({
      title: "Permisos OK",
      description: "Micrófono habilitado",
      color: "success",
    });
  } catch (error) {
    console.error("Error accessing microphone:", error);
    addNotification(
      "error",
      "Permisos denegados",
      "No se pudo acceder al micrófono"
    );
    toast.add({
      title: "Error",
      description: "Permisos de micrófono denegados",
      color: "error",
    });
  }
};

const startRecording = async (): Promise<void> => {
  try {
    audioStream = await navigator.mediaDevices.getUserMedia({ audio: true });
    mediaRecorder = new MediaRecorder(audioStream);

    const audioChunks: Blob[] = [];

    mediaRecorder.ondataavailable = (event: BlobEvent) => {
      audioChunks.push(event.data);
    };

    mediaRecorder.onstop = () => {
      const audioBlob = new Blob(audioChunks, { type: "audio/wav" });
      console.log("Audio grabado:", audioBlob);
      addNotification(
        "info",
        "Grabación completada",
        `Audio de ${recordingTime.value}s guardado`
      );
    };

    mediaRecorder.start();
    isRecording.value = true;
    recordingTime.value = 0;

    recordingInterval = setInterval(() => {
      recordingTime.value++;
    }, 1000);

    addNotification("info", "Grabación iniciada", "Micrófono activado");
  } catch (error) {
    console.error("Error starting recording:", error);
    addNotification(
      "error",
      "Error de grabación",
      "No se pudo iniciar la grabación"
    );
  }
};

const stopRecording = (): void => {
  if (mediaRecorder && isRecording.value) {
    mediaRecorder.stop();
    isRecording.value = false;

    if (recordingInterval) {
      clearInterval(recordingInterval);
      recordingInterval = null;
    }

    if (audioStream) {
      audioStream.getTracks().forEach((track) => track.stop());
      audioStream = null;
    }

    addNotification(
      "success",
      "Grabación detenida",
      "Audio procesado correctamente"
    );
  }
};

// Funciones de notificaciones
const addNotification = (
  type: Notification["type"],
  title: string,
  message: string
): void => {
  notifications.value.unshift({
    type,
    title,
    message,
    timestamp: new Date(),
  });

  if (notifications.value.length > 10) {
    notifications.value = notifications.value.slice(0, 10);
  }
};

const showTestNotification = (): void => {
  const types: Notification["type"][] = ["info", "success", "warning", "error"];
  const randomIndex = Math.floor(Math.random() * types.length);
  const type: Notification["type"] = types[randomIndex] ?? "info";

  addNotification(
    type,
    "Aviso de prueba",
    `Esta es una notificación de tipo ${type} generada automáticamente`
  );

  const colorMap = {
    error: "error",
    success: "success",
    warning: "yellow",
    info: "info",
  } as const;

  toast.add({
    title: "Aviso de prueba",
    description: `Notificación ${type} creada`,
  });
};

// Utilidades
const formatTime = (date: Date): string => {
  return new Intl.DateTimeFormat("es-ES", {
    hour: "2-digit",
    minute: "2-digit",
    second: "2-digit",
  }).format(date);
};

const getNotificationClass = (type: Notification["type"]): string => {
  const classMap = {
    info: "border-blue-500 bg-blue-50 dark:bg-blue-900/20",
    success: "border-green-500 bg-green-50 dark:bg-green-900/20",
    warning: "border-yellow-500 bg-yellow-50 dark:bg-yellow-900/20",
    error: "border-red-500 bg-red-50 dark:bg-red-900/20",
  };
  return classMap[type];
};

// Verificaciones del navegador
const checkBrowserSupport = (): void => {
  if (!window.WebSocket) {
    addNotification(
      "error",
      "Sin soporte",
      "WebSocket no es compatible con este navegador"
    );
  }

  if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
    addNotification(
      "error",
      "Sin soporte",
      "Micrófono no es compatible con este navegador"
    );
  }
};

// Lifecycle hooks
onMounted(() => {
  checkBrowserSupport();
});

onUnmounted(() => {
  if (socket) {
    socket.close();
  }
  if (mediaRecorder && isRecording.value) {
    stopRecording();
  }
  if (recordingInterval) {
    clearInterval(recordingInterval);
  }
});
</script>

<style scoped>
.animate-pulse {
  animation: pulse 1s infinite;
}

@keyframes pulse {
  0%,
  100% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
}
</style>
