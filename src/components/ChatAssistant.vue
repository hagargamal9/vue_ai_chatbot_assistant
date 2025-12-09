<template>
  <div class="ai-assistant-container">
    <!-- Floating Button -->
    <transition name="fab">
      <button 
        v-if="!isOpen" 
        @click="toggleChat"
        class="floating-button"
        aria-label="Open AI Assistant"
      >
        <LuMessageCircleMore :size="24" />
      </button>
    </transition>

    <!-- Chat Window -->
    <transition name="chat">
      <div v-if="isOpen" class="chat-window">
        <!-- Header -->
        <div class="chat-header">
          <div class="header-content">
            <div class="status-indicator"></div>
            <span class="header-title">AI Assistant</span>
          </div>
          <button @click="toggleChat" class="close-button" aria-label="Close chat">
            <LuX :size="20" />
          </button>
        </div>

        <!-- Messages -->
        <div class="chat-messages" ref="messagesContainer">
          <div 
            v-for="(message, index) in messages" 
            :key="index"
            :class="['message', message.type === 'assistant' ? 'assistant-message' : 'user-message']"
          >
            <div v-if="message.type === 'assistant'" class="message-avatar">
              <LuBot :size="20" />
            </div>
            <div class="message-content">
              <div :class="['message-bubble', message.type === 'assistant' ? 'assistant-bubble' : 'user-bubble']">
                {{ message.text }}
              </div>
              <div v-if="message.type === 'assistant'" class="message-time">{{ message.time }}</div>
            </div>
          </div>

          <!-- Loading Indicator -->
          <div v-if="isTyping" class="message assistant-message">
            <div class="message-avatar">
              <LuBot :size="20" />
            </div>
            <div class="message-content">
              <div class="message-bubble assistant-bubble typing-indicator">
                <div class="typing-dots">
                  <span></span>
                  <span></span>
                  <span></span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Quick Actions -->
        <div class="quick-actions">
          <button 
            v-for="(action, index) in quickActions" 
            :key="index"
            @click="handleQuickAction(action)"
            class="action-button"
          >
            {{ action }}
          </button>
        </div>

        <!-- Input -->
        <div class="chat-input">
          <button class="attach-button" aria-label="Attach file">
            <LuPaperclip :size="20" />
          </button>
          <input 
            v-model="inputMessage"
            type="text" 
            placeholder="Type your message..."
            @keyup.enter="sendMessage"
            :disabled="isTyping"
            class="message-input"
          />
          <button 
            @click="sendMessage" 
            :disabled="!inputMessage.trim() || isTyping"
            class="send-button" 
            aria-label="Send message"
          >
            <LuSendHorizontal :size="20" />
          </button>
        </div>
      </div>
    </transition>
  </div>
</template>

<script>
import { 
  LuMessageCircleMore, 
  LuX, 
  LuBot, 
  LuPaperclip, 
  LuSendHorizontal,

} from 'vue-icons-plus/lu'

export default {
  name: 'AIAssistant',
  components: {
    LuMessageCircleMore,
    LuX,
    LuBot,
    LuPaperclip,
    LuSendHorizontal
  },
  data() {
    return {
      isOpen: false,
      inputMessage: '',
      isTyping: false,
      messages: [
        {
          type: 'assistant',
          text: 'Hello! How can I help you today? 👋',
          time: this.getCurrentTime()
        }
      ],
      quickActions: ['Show reports', 'Analyze data', 'List assets'],
      aiResponses: [
        "I'd be happy to help you with that! Let me gather the information for you.",
        "Great question! Based on the data available, here's what I found...",
        "I've analyzed your request. Here are the key insights you're looking for.",
        "Certainly! I can assist you with that. Let me process this information.",
        "I understand what you need. Here's a comprehensive overview of the situation.",
        "Thanks for reaching out! I've compiled the relevant data for you.",
        "Perfect! I can provide you with detailed information on that topic.",
        "I've processed your query. Here are the results you requested."
      ]
    }
  },
  methods: {
    toggleChat() {
      this.isOpen = !this.isOpen
      if (this.isOpen) {
        this.$nextTick(() => {
          this.scrollToBottom()
        })
      }
    },
    
    getCurrentTime() {
      const now = new Date()
      return now.toLocaleTimeString('en-US', { 
        hour: 'numeric', 
        minute: '2-digit',
        hour12: true 
      })
    },
    
    async sendMessage() {
      if (!this.inputMessage.trim() || this.isTyping) return

      const userMessage = this.inputMessage.trim()
      
      // Add user message
      this.messages.push({
        type: 'user',
        text: userMessage,
        time: this.getCurrentTime()
      })
      
      // Clear input
      this.inputMessage = ''
      
      // Scroll to bottom
      this.$nextTick(() => {
        this.scrollToBottom()
      })
      
      // Show typing indicator
      this.isTyping = true
      
      // Scroll to show typing indicator
      setTimeout(() => {
        this.scrollToBottom()
      }, 100)
      
      // Simulate AI response after 2 seconds
      setTimeout(() => {
        this.isTyping = false
        
        // Add AI response
        const randomResponse = this.aiResponses[Math.floor(Math.random() * this.aiResponses.length)]
        this.messages.push({
          type: 'assistant',
          text: randomResponse,
          time: this.getCurrentTime()
        })
        
        // Scroll to bottom after response
        this.$nextTick(() => {
          this.scrollToBottom()
        })
      }, 2000)
    },
    
    handleQuickAction(action) {
      // Simulate clicking on quick action
      this.inputMessage = action
      this.sendMessage()
    },
    
    scrollToBottom() {
      if (this.$refs.messagesContainer) {
        const container = this.$refs.messagesContainer
        container.scrollTop = container.scrollHeight
      }
    }
  }
}
</script>

<style scoped>
.ai-assistant-container {
  position: fixed;
  bottom: 24px;
  right: 24px;
  z-index: 1000;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
}

/* Floating Button */
.floating-button {
  width: 56px;
  height: 56px;
  border-radius: 50%;
  background: linear-gradient(135deg, #b8860b 0%, #daa520 100%);
  border: none;
  box-shadow: 0 4px 12px rgba(184, 134, 11, 0.4);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
  color: white;
}

.floating-button:hover {
  transform: scale(1.1);
  box-shadow: 0 6px 20px rgba(184, 134, 11, 0.5);
}

.floating-button:active {
  transform: scale(0.95);
}

/* Chat Window */
.chat-window {
  width: 380px;
  height: 600px;
  background: white;
  border-radius: 16px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.12);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

@media (max-width: 420px) {
  .chat-window {
    width: 90vw;
    height: 70vh;
  }
}

/* Header */
.chat-header {
  background: linear-gradient(135deg, #b8860b 0%, #daa520 100%);
  padding: 16px 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  color: white;
}

.header-content {
  display: flex;
  align-items: center;
  gap: 10px;
}

.status-indicator {
  width: 8px;
  height: 8px;
  background: #10b981;
  border-radius: 50%;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
}

.header-title {
  font-size: 16px;
  font-weight: 600;
}

.close-button {
  background: rgba(255, 255, 255, 0.2);
  border: none;
  /* width: 32px;
  height: 32px; */
  padding: 8px;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s;
  color: white;
}

.close-button svg {
  width: 14px;
  height: 14px;
}

.close-button:hover {
  background: rgba(255, 255, 255, 0.3);
}

/* Messages */
.chat-messages {
  flex: 1;
  padding: 20px;
  overflow-y: auto;
  background: #f9fafb;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.message {
  display: flex;
  gap: 12px;
  animation: messageSlide 0.3s ease;
}

@keyframes messageSlide {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.assistant-message {
  align-items: flex-start;
}

.user-message {
  justify-content: flex-end;
}

.message-avatar {
  width: 36px;
  height: 36px;
  background: linear-gradient(135deg, #b8860b 0%, #daa520 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  color: white;
}

.message-content {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
  max-width: 70%;
}

.message-bubble {
  padding: 12px 16px;
  border-radius: 12px;
  font-size: 14px;
  line-height: 1.5;
}

.assistant-bubble {
  background: white;
  color: #1f2937;
  border-bottom-left-radius: 4px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
  text-align: start;
  border: 1px solid #e5e7eb;
}

.user-bubble {
  background: linear-gradient(135deg, #b8860b 0%, #daa520 100%);
  color: white;
  border-bottom-right-radius: 4px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.1);
  text-align: end;
}

.message-time {
  font-size: 11px;
  color: #9ca3af;
  padding-left: 4px;
}

/* Typing Indicator */
.typing-indicator {
  padding: 16px 20px;
}

.typing-dots {
  display: flex;
  gap: 4px;
  align-items: center;
}

.typing-dots span {
  width: 8px;
  height: 8px;
  background: #9ca3af;
  border-radius: 50%;
  animation: typing 1.4s infinite;
}

.typing-dots span:nth-child(2) {
  animation-delay: 0.2s;
}

.typing-dots span:nth-child(3) {
  animation-delay: 0.4s;
}

@keyframes typing {
  0%, 60%, 100% {
    transform: translateY(0);
    opacity: 0.7;
  }
  30% {
    transform: translateY(-10px);
    opacity: 1;
  }
}

/* Quick Actions */
.quick-actions {
  padding: 12px 20px;
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
  background: white;
  border-top: 1px solid #e5e7eb;
}

.action-button {
  padding: 8px 14px;
  background: white;
  border: 1px solid #e5e7eb;
  border-radius: 20px;
  font-size: 13px;
  color: #4b5563;
  cursor: pointer;
  transition: all 0.2s;
  white-space: nowrap;
}

.action-button:hover {
  background: #f3f4f6;
  border-color: #d1d5db;
}

.action-button:active {
  transform: scale(0.98);
}

/* Input */
.chat-input {
  padding: 16px 20px;
  background: white;
  border-top: 1px solid #e5e7eb;
  display: flex;
  gap: 12px;
  align-items: center;
}

.attach-button {
  background: none;
  border: none;
  cursor: pointer;
  padding: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: background 0.2s;
  color: #6b7280;
}

.attach-button:hover {
  background: #f3f4f6;
}

.message-input {
  flex: 1;
  border: none;
  outline: none;
  font-size: 14px;
  color: #1f2937;
}

.message-input::placeholder {
  color: #9ca3af;
}

.message-input:disabled {
  background: transparent;
  opacity: 0.6;
}

.send-button {

  aspect-ratio: 1 / 1 ;
  background: linear-gradient(135deg, #b8860b 0%, #daa520 100%);
  border: none;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
  color: white;
  padding: 12px;
}

.send-button svg {
  width: 16px;
  height: 16px;
}


.send-button:hover:not(:disabled) {
  transform: scale(1.05);
  box-shadow: 0 2px 8px rgba(184, 134, 11, 0.3);
}

.send-button:active:not(:disabled) {
  transform: scale(0.95);
}

.send-button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* Animations */
.fab-enter-active, .fab-leave-active {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.fab-enter-from, .fab-leave-to {
  opacity: 0;
  transform: scale(0) rotate(180deg);
}

.chat-enter-active {
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

.chat-leave-active {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.chat-enter-from {
  opacity: 0;
  transform: translateY(20px) scale(0.9);
}

.chat-leave-to {
  opacity: 0;
  transform: translateY(20px) scale(0.95);
}

/* Scrollbar */
.chat-messages::-webkit-scrollbar {
  width: 6px;
}

.chat-messages::-webkit-scrollbar-track {
  background: transparent;
}

.chat-messages::-webkit-scrollbar-thumb {
  background: #d1d5db;
  border-radius: 3px;
}

.chat-messages::-webkit-scrollbar-thumb:hover {
  background: #9ca3af;
}
</style>