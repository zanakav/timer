<template>
  <div class="page">
    <div class="pomodoro-card">
      <div class="tomato" aria-hidden="true">
        <div class="tomato-leaves"></div>
        <p class="timer">{{ displayTime }}</p>
      </div>

      <p v-if="restMessage" class="rest-message">Пора отдохнуть!</p>

      <div class="controls">
        <button type="button" class="btn btn-start" @click="start_pause">{{ s_p_n }}</button>
        <button type="button" class="btn btn-reset" @click="reset">Сброс</button>
      </div>
    </div>
  </div>
</template>

<script>
const WORK_SECONDS = 25 * 60

export default {
  data() {
    return {
      secondsLeft: WORK_SECONDS,
      timerId: null,
      running: false,
      restMessage: false,
      s_p: false,
      s_p_n: "Старт",
    }
  },
  computed: {
    displayTime() {
      const m = Math.floor(this.secondsLeft / 60)
      const s = this.secondsLeft % 60
      return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`
    },
  },
  beforeUnmount() {
    this.clearTimer()
  },
  methods: {
    clearTimer() {
      if (this.timerId !== null) {
        clearInterval(this.timerId)
        this.timerId = null
      }
      this.running = false
    },

    s_p_name() {
      this.s_p = !this.s_p
      if (this.s_p == true) {
        this.s_p_n = "Пауза"
      } else {
        this.s_p_n = "Старт"
      }
    },

    start_pause() {
      if (this.timerId !== null) {
        clearInterval(this.timerId)
        this.timerId = null
      } else {
        this.timerId = setInterval(() => {
          if (this.secondsLeft <= 1) {
            this.secondsLeft = 0
            this.clearTimer()
            this.restMessage = true
              return
            }
            this.secondsLeft -= 1
          }, 1000)
      }
      this.running = !this.running
      this.s_p_name()
    },

    reset() {
      this.clearTimer()
      this.secondsLeft = WORK_SECONDS
    }
  }
  }

</script>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  background: #1a1a1a;
  font-family: system-ui, -apple-system, 'Segoe UI', sans-serif;
}

.page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
}

.pomodoro-card {
  width: min(520px, 100%);
  padding: 48px 32px 40px;
  background: #ff6347;
  border: 4px solid #1a1a1a;
  border-radius: 255px 15px 225px 15px / 15px 225px 15px 255px;
  box-shadow: 6px 6px 0 #1a1a1a;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 28px;
}

.tomato {
  position: relative;
  width: 220px;
  height: 160px;
  background: #ffd700;
  border: 4px solid #1a1a1a;
  border-radius: 75% 75% 100% 100% / 75% 75% 100% 100%;
  box-shadow: 5px 5px 0 #1a1a1a;
  display: flex;
  align-items: center;
  justify-content: center;
}

.tomato-leaves {
  position: absolute;
  top: -28px;
  left: 50%;
  transform: translateX(-50%);
  width: 70px;
  height: 36px;
  background: #228b22;
  border: 3px solid #1a1a1a;
  border-radius: 40% 40% 10% 10% / 60% 60% 40% 40%;
  box-shadow: 3px 3px 0 #1a1a1a;
}

.tomato-leaves::before,
.tomato-leaves::after {
  content: '';
  position: absolute;
  top: 6px;
  width: 14px;
  height: 22px;
  background: #228b22;
  border: 3px solid #1a1a1a;
  border-radius: 25% 100% 20% 20%;
}

.tomato-leaves::before {
  left: -18px;
  transform: rotate(-25deg);
}

.tomato-leaves::after {
  right: -18px;
  transform: rotate(25deg);
  border-radius: 100% 25% 20% 20%;
}

.timer {
  margin: 0;
  font-family: 'Rubik Mono One', 'Courier New', monospace;
  font-size: 2.4rem;
  color: #fff;
  text-shadow: 2px 2px 0 #1a1a1a;
  letter-spacing: 0.05em;
}

.rest-message {
  margin: 0;
  padding: 10px 18px;
  background: #fff;
  color: #1a1a1a;
  font-weight: 700;
  font-size: 1.1rem;
  border: 3px solid #1a1a1a;
  border-radius: 12px 28px 14px 26px / 26px 14px 28px 12px;
  box-shadow: 3px 3px 0 #1a1a1a;
}

.controls {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  justify-content: center;
}

.btn {
  min-width: 110px;
  padding: 12px 20px;
  border: 3px solid #1a1a1a;
  border-radius: 18px 22px 16px 24px / 22px 16px 24px 18px;
  color: #fff;
  font-weight: 700;
  font-size: 0.95rem;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  cursor: pointer;
  box-shadow: 4px 4px 0 #1a1a1a;
  transition: transform 0.1s ease;
}

.btn:hover {
  transform: translate(-1px, -1px);
  box-shadow: 5px 5px 0 #1a1a1a;
}

.btn:active {
  transform: translate(2px, 2px);
  box-shadow: 2px 2px 0 #1a1a1a;
}

.btn-start {
  background: #5cb85c;
}

.btn-pause {
  background: #4a9e4a;
}

.btn-reset {
  background: #c08e8e;
}
</style>
