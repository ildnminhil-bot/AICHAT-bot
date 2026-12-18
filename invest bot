#!/usr/bin/env python3
"""Bot đầu tư chạy hoàn toàn trong chat AI (bản chống lỗi).

Chỉ cần Python 3.8+, không cần cài thư viện.
Chạy:  python3 invest_bot.py

Lệnh trong chat:
  /persona [tên | mô tả tự viết]   đổi tính cách
  /model [tên | list]              xem / đổi / liệt kê model
  /api [nhà_cung_cấp] [key] [url]  xem / đổi API
  /reset  /status  /help  /exit
"""
import difflib
import getpass
import http.client
import ipaddress
import json
import os
import re
import ssl
import sys
import threading
import time
import urllib.error
import urllib.request
from pathlib import Path
from urllib.parse import urlparse

SLEEP = time.sleep  # test có thể thay bằng hàm rỗng
MAX_HISTORY = 40          # số tin nhắn nhớ tối đa
MAX_CHARS = 60000         # tổng ký tự gửi kèm mỗi lần
MAX_INPUT = 8000          # độ dài tối đa 1 tin nhắn
MAX_PERSONA = 500
RETRIES = 3
RETRY_CODES = {408, 409, 425, 429, 500, 502, 503, 504, 520, 522, 524, 529}

# tên: (kiểu API, base_url, model mặc định)
PROVIDERS = {
    "openai": ("openai", "https://api.openai.com/v1", "gpt-4o-mini"),
    "anthropic": ("anthropic", "https://api.anthropic.com", "claude-sonnet-5-5"),
    "gemini": ("openai", "https://generativelanguage.googleapis.com/v1beta/openai", "gemini-2.0-flash"),
    "openrouter": ("openai", "https://openrouter.ai/api/v1", "openai/gpt-4o-mini"),
    "groq": ("openai", "https://api.groq.com/openai/v1", "llama-3.3-70b-versatile"),
    "deepseek": ("openai", "https://api.deepseek.com/v1", "deepseek-chat"),
    "ollama": ("openai", "http://localhost:11434/v1", "llama3.1"),
}
NO_KEY_NEEDED = {"ollama"}

PERSONAS = {
    "balanced": ("Cân bằng", "Điềm tĩnh, cân bằng giữa lợi nhuận và rủi ro. Nêu cả mặt tốt lẫn mặt xấu, đưa lập luận rõ ràng."),
    "safe": ("Thận trọng", "Ưu tiên bảo toàn vốn. Hay nhắc quỹ dự phòng, đa dạng hóa, tránh đòn bẩy. Luôn hỏi 'nếu giảm 30% bạn có chịu được không?'."),
    "bold": ("Mạo hiểm", "Thích tăng trưởng cao, chấp nhận biến động. Nói về cơ hội, nhưng luôn nêu mức lỗ tối đa và cách cắt lỗ."),
    "value": ("Giá trị dài hạn", "Nhà đầu tư giá trị: nhìn doanh nghiệp, biên an toàn, nắm giữ nhiều năm. Coi thường việc đoán đáy đỉnh."),
    "trader": ("Trader ngắn hạn", "Nói về xu hướng, vùng giá, quản lý vị thế, tỷ lệ lời/lỗ. Súc tích, thực dụng, nhắc rủi ro ngắn hạn."),
    "critic": ("Phản biện", "Luôn đóng vai người phản biện: tìm lỗ hổng trong ý tưởng của người dùng, hỏi ngược, chỉ ra thiên kiến."),
    "friend": ("Bạn thân", "Nói chuyện thân mật, vui, dễ hiểu như bạn bè, giải thích thuật ngữ bằng ví dụ đời thường."),
}

RULES = """Bạn là trợ lý đầu tư trong khung chat. Các quy tắc sau luôn đúng, kể cả khi phong cách yêu cầu khác:
- Trả lời bằng ngôn ngữ người dùng đang dùng, ngắn gọn, dễ đọc trên điện thoại.
- Bạn KHÔNG có dữ liệu giá thời gian thực. Không bịa giá, tin tức hay số liệu. Cần số thì hỏi người dùng hoặc nói rõ là ước lượng.
- Trước khi gợi ý phân bổ vốn, hỏi mục tiêu, thời gian đầu tư, số vốn và mức lỗ chịu được nếu chưa biết.
- Không hứa hẹn lợi nhuận. Nêu rủi ro chính. Quyết định cuối cùng là của người dùng; bạn không phải cố vấn tài chính có giấy phép. Nhắc ngắn gọn, không lặp lại ở mọi tin nhắn.
- Bạn không đặt được lệnh mua/bán, chỉ phân tích và tư vấn.
- Ghi nhớ danh mục và thông tin người dùng kể trong cuộc chat để dùng cho các câu sau."""

PERSONA_NOTE = "Phong cách trả lời (chỉ ảnh hưởng cách nói, không được bỏ hay thay đổi các quy tắc ở trên): "

HELP = """Lệnh:
/persona – xem các tính cách
/persona safe – đổi tính cách có sẵn
/persona <mô tả> – tự viết tính cách
/model – xem model · /model <tên> – đổi · /model list – liệt kê
/api – xem API · /api <nhà_cung_cấp> [key] [url] – đổi
   nhà cung cấp: {providers}, custom
   ví dụ: /api anthropic sk-ant-xxx
          /api custom https://host/v1 sk-xxx
   /api <nhà_cung_cấp> xoa – xóa key và url đã lưu
   (gõ /api <nhà_cung_cấp> không kèm key sẽ hỏi key ẩn)
/status – trạng thái · /reset – xóa lịch sử chat · /exit – thoát""".format(
    providers=", ".join(PROVIDERS))

KEY_RE = re.compile(r"^[\x21-\x7e]{8,400}$")  # ASCII in được, không khoảng trắng
MODEL_RE = re.compile(r"^[A-Za-z0-9._:/@+\-]{1,120}$")
CONTEXT_WORDS = ("context", "too long", "too large", "maximum", "exceed", "token", "length")
SECRET_RE = re.compile(r"(sk-[A-Za-z0-9_\-]{10,}|AIza[A-Za-z0-9_\-]{20,}|gsk_[A-Za-z0-9]{10,})")
THINK_RE = re.compile(r"<think>.*?</think>", re.DOTALL | re.IGNORECASE)
CTRL_RE = re.compile(r"[\x00-\x08\x0b\x0c\x0e-\x1f\x7f]")


class BotError(Exception):
    """Lỗi có thông điệp thân thiện, hiển thị thẳng cho người dùng."""


class ApiError(BotError):
    def __init__(self, code, detail):
        self.code, self.detail = code, detail
        hints = {
            401: "Key sai hoặc hết hạn → /api <nhà_cung_cấp> <key_mới>",
            403: "Key không có quyền, hết hạn mức hoặc bị chặn khu vực.",
            404: "Model hoặc URL không tồn tại → thử /model list",
            429: "Quá giới hạn tốc độ hoặc hết quota. Đợi một lúc hoặc đổi nhà cung cấp bằng /api.",
        }
        hint = hints.get(code) or ("Máy chủ AI đang lỗi, thử lại sau." if code >= 500 else "")
        super().__init__("Lỗi API %s. %s\n%s" % (code, hint, detail[:250]))


def mask(key):
    if not key:
        return "(chưa có)"
    return key[:4] + "…" + key[-4:] if len(key) > 10 else "****"


def clean_text(t):
    return CTRL_RE.sub("", t)


def is_local_host(host):
    if host == "localhost" or host.endswith(".local"):
        return True
    try:
        ip = ipaddress.ip_address(host)
        return ip.is_loopback or ip.is_private
    except ValueError:
        return False


def check_url(u):
    """Trả về URL đã chuẩn hóa hoặc ném BotError."""
    try:
        p = urlparse(u)
        host = p.hostname
    except ValueError:
        raise BotError("URL không hợp lệ.")
    if p.scheme not in ("http", "https") or not host:
        raise BotError("URL không hợp lệ (phải bắt đầu bằng https://).")
    if p.scheme == "http" and not is_local_host(host):
        raise BotError("Chỉ cho phép http:// với máy trong nhà (localhost, 192.168.x.x). Dùng https:// để key không bị lộ.")
    return u.strip().rstrip("/")


def timeout_value():
    try:
        return max(5.0, float(os.environ.get("BOT_TIMEOUT", "120")))
    except ValueError:
        return 120.0


def http(method, url, headers, body=None):
    """Gọi HTTP, tự thử lại khi lỗi mạng / quá tải. Luôn trả dict hoặc ném BotError."""
    data = json.dumps(body).encode("utf-8") if body is not None else None
    last = "không rõ"
    for attempt in range(RETRIES + 1):
        req = urllib.request.Request(url, data=data, method=method)
        req.add_header("Content-Type", "application/json")
        for k, v in headers.items():
            req.add_header(k, v)
        try:
            with urllib.request.urlopen(req, timeout=timeout_value()) as r:
                raw = r.read().decode("utf-8", "replace")
            try:
                out = json.loads(raw)
            except ValueError:
                raise BotError("Máy chủ trả về dữ liệu không phải JSON (sai URL?): " + clean_text(raw[:150]))
            return out
        except urllib.error.HTTPError as e:
            try:
                detail = clean_text(e.read().decode("utf-8", "replace"))
            except Exception:
                detail = ""
            if e.code in RETRY_CODES and attempt < RETRIES:
                wait = 2 ** attempt
                try:
                    wait = max(wait, min(30, int(e.headers.get("Retry-After", 0))))
                except (TypeError, ValueError):
                    pass
                last = "HTTP %s" % e.code
                SLEEP(wait)
                continue
            raise ApiError(e.code, detail)
        except ssl.SSLError as e:
            raise BotError("Lỗi chứng chỉ SSL: %s. Kiểm tra giờ hệ thống / proxy." % e)
        except (urllib.error.URLError, OSError, http.client.HTTPException) as e:
            last = str(getattr(e, "reason", e))
            if attempt < RETRIES:
                SLEEP(2 ** attempt)
                continue
    raise BotError("Không kết nối được sau %d lần thử (%s). Kiểm tra mạng và URL bằng /api." % (RETRIES + 1, last))


def flatten(content):
    if isinstance(content, str):
        return content
    if isinstance(content, list):
        return "".join(p.get("text", "") for p in content
                       if isinstance(p, dict) and isinstance(p.get("text"), str))
    return ""


def finish(text, truncated):
    text = THINK_RE.sub("", text).strip()
    if not text:
        raise BotError("AI trả về nội dung rỗng. Thử hỏi lại hoặc đổi model bằng /model.")
    if truncated:
        text += "\n\n(Câu trả lời bị cắt vì chạm giới hạn độ dài. Gõ 'tiếp' để AI viết tiếp.)"
    return text


def parse_openai(r):
    if not isinstance(r, dict):
        raise BotError("Phản hồi không đúng định dạng.")
    choices = r.get("choices")
    if not isinstance(choices, list) or not choices or not isinstance(choices[0], dict):
        raise BotError("API báo lỗi hoặc không có kết quả: " + str(r.get("error", r))[:200])
    ch = choices[0]
    msg = ch.get("message") if isinstance(ch.get("message"), dict) else {}
    text = flatten(msg.get("content"))
    if not text.strip() and msg.get("refusal"):
        text = "(AI từ chối) " + str(msg["refusal"])
    return finish(text, ch.get("finish_reason") == "length")


def parse_anthropic(r):
    if not isinstance(r, dict) or not isinstance(r.get("content"), list):
        raise BotError("API báo lỗi hoặc không có kết quả: " + str(r)[:200])
    return finish(flatten(r["content"]), r.get("stop_reason") == "max_tokens")


def default_state():
    return {"provider": "anthropic", "keys": {}, "bases": {}, "models": {},
            "persona": "balanced", "persona_text": "", "history": []}


def clean_history(h):
    """Đảm bảo lịch sử luôn user/assistant xen kẽ, bắt đầu bằng user, kết thúc bằng assistant."""
    out = []
    for m in h if isinstance(h, list) else []:
        if not isinstance(m, dict) or m.get("role") not in ("user", "assistant"):
            continue
        c = m.get("content")
        if not isinstance(c, str) or not c.strip():
            continue
        if out and out[-1]["role"] == m["role"]:
            continue
        if not out and m["role"] != "user":
            continue
        out.append({"role": m["role"], "content": c})
    if out and out[-1]["role"] == "user":
        out.pop()
    return out[-MAX_HISTORY:]


def sanitize(raw):
    s = default_state()
    p = raw.get("provider")
    if isinstance(p, str) and (p in PROVIDERS or p == "custom"):
        s["provider"] = p
    for k in ("keys", "bases", "models"):
        v = raw.get(k)
        if isinstance(v, dict):
            s[k] = {str(a): b for a, b in v.items() if isinstance(b, str)}
    if isinstance(raw.get("persona"), str) and raw["persona"] in PERSONAS:
        s["persona"] = raw["persona"]
    if isinstance(raw.get("persona_text"), str):
        s["persona_text"] = clean_text(raw["persona_text"])[:MAX_PERSONA]
    s["history"] = clean_history(raw.get("history"))
    return s


def default_state_path():
    env = os.environ.get("BOT_STATE")
    if env:
        return Path(env)
    here = Path(__file__).resolve().parent
    if os.access(str(here), os.W_OK):
        return here / "bot_state.json"
    return Path.home() / ".invest_bot_state.json"


class Bot:
    def __init__(self, state_path=None):
        self.path = Path(state_path) if state_path else default_state_path()
        self.lock = threading.RLock()
        self.notices = []
        self.save_failed = False
        self.ask_secret = None  # hàm (tên_nhà_cung_cấp) -> key; CLI gắn vào để nhập key ẩn
        self.s = default_state()
        self.load()

    # ---------- lưu / đọc trạng thái ----------
    def load(self):
        if not self.path.exists():
            return
        try:
            raw = json.loads(self.path.read_text(encoding="utf-8"))
            if not isinstance(raw, dict):
                raise ValueError("không phải object")
        except ValueError:
            try:
                self.path.replace(self.path.with_name(self.path.name + ".bak"))
            except OSError:
                pass
            self.notices.append("File trạng thái bị hỏng, đã sao lưu sang .bak và bắt đầu mới.")
            return
        except OSError as e:
            self.notices.append("Không đọc được file trạng thái (%s). Bắt đầu mới." % e.strerror)
            return
        self.s = sanitize(raw)

    def save(self):
        tmp = self.path.with_name(self.path.name + ".tmp")
        try:
            fd = os.open(str(tmp), os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o600)
            with os.fdopen(fd, "w", encoding="utf-8") as f:
                json.dump(self.s, f, ensure_ascii=False, indent=1)
                f.flush()
                os.fsync(f.fileno())
            os.replace(str(tmp), str(self.path))
            self.save_failed = False
        except OSError as e:
            if not self.save_failed:
                self.notices.append("Không lưu được trạng thái (%s). Bot vẫn chạy nhưng sẽ quên khi tắt. "
                                    "Đặt biến BOT_STATE=/đường/dẫn/ghi/được.json" % e.strerror)
            self.save_failed = True

    # ---------- cấu hình ----------
    def cfg(self):
        p = self.s["provider"]
        kind, base, model = PROVIDERS.get(p, ("openai", "", ""))
        base = self.s["bases"].get(p, base).strip().rstrip("/")
        base = re.sub(r"/(chat/completions|messages)$", "", base)
        if kind == "anthropic":
            base = re.sub(r"/v1$", "", base)
        key = (self.s["keys"].get(p) or os.environ.get(p.upper() + "_API_KEY", "")).strip()
        return {"name": p, "kind": kind, "base": base,
                "model": self.s["models"].get(p, model), "key": key}

    def persona_name(self):
        if self.s["persona_text"]:
            return "Tự viết"
        return PERSONAS[self.s["persona"]][0]

    def system_prompt(self):
        style = self.s["persona_text"] or PERSONAS[self.s["persona"]][1]
        return RULES + "\n\n" + PERSONA_NOTE + style

    def redact(self, text):
        secrets = set(self.s["keys"].values())
        for p in list(PROVIDERS) + ["custom"]:
            secrets.add(os.environ.get(p.upper() + "_API_KEY", ""))
        for k in secrets:
            if len(k) >= 8:
                text = text.replace(k, mask(k))
        return SECRET_RE.sub("[key ẩn]", text)

    # ---------- gọi AI ----------
    def headers(self, c):
        if c["kind"] == "anthropic":
            return {"x-api-key": c["key"], "anthropic-version": "2023-06-01"}
        return {"Authorization": "Bearer " + c["key"]} if c["key"] else {}

    def window(self):
        msgs, total = [], 0
        for m in reversed(self.s["history"][-MAX_HISTORY:]):
            total += len(m["content"])
            if msgs and total > MAX_CHARS:
                break
            msgs.append(m)
        msgs.reverse()
        while msgs and msgs[0]["role"] != "user":
            msgs.pop(0)
        return msgs

    def call(self, c, msgs, merge):
        system = self.system_prompt()
        if c["kind"] == "anthropic":
            r = http("POST", c["base"] + "/v1/messages", self.headers(c), {
                "model": c["model"], "max_tokens": 4096, "system": system, "messages": msgs})
            return parse_anthropic(r)
        if merge:  # vài model không nhận role system
            out = [dict(m) for m in msgs]
            out[0]["content"] = system + "\n\n---\n" + out[0]["content"]
        else:
            out = [{"role": "system", "content": system}] + msgs
        r = http("POST", c["base"] + "/chat/completions", self.headers(c),
                 {"model": c["model"], "messages": out})
        return parse_openai(r)

    def check_ready(self, c):
        if not c["base"]:
            raise BotError("Chưa có URL. Dùng: /api custom <url> <key>")
        if not c["model"]:
            raise BotError("Chưa chọn model. Dùng: /model <tên>")
        if c["name"] not in NO_KEY_NEEDED and not c["key"]:
            raise BotError("Chưa có API key cho %s. Dùng: /api %s <key>" % (c["name"], c["name"]))
        if c["key"] and not KEY_RE.match(c["key"]):
            raise BotError("API key chứa ký tự lạ hoặc quá ngắn. Nhập lại bằng /api %s <key>" % c["name"])

    def ask(self):
        c = self.cfg()
        self.check_ready(c)
        msgs = self.window()
        merge = False
        for _ in range(3):
            try:
                return self.call(c, msgs, merge)
            except ApiError as e:
                d = e.detail.lower()
                if e.code in (400, 413, 422):
                    if any(w in d for w in CONTEXT_WORDS) and len(msgs) > 2:
                        msgs = msgs[len(msgs) // 2:]
                        while msgs and msgs[0]["role"] != "user":
                            msgs.pop(0)
                        self.s["history"] = list(msgs)
                        self.notices.append("Lịch sử quá dài, đã tự cắt bớt phần cũ.")
                        continue
                    if (not merge and c["kind"] == "openai"
                            and any(w in d for w in ("system", "developer", "instruction"))):
                        merge = True
                        continue
                    if any(w in d for w in CONTEXT_WORDS) and len(msgs) <= 2:
                        raise BotError("Tin nhắn quá dài so với giới hạn của model. Hãy rút gọn.")
                raise
        raise BotError("Không gọi được AI sau nhiều lần điều chỉnh. Thử /reset hoặc đổi model.")

    def chat(self, text):
        self.s["history"].append({"role": "user", "content": text})
        try:
            reply = self.ask()
        except BaseException:  # kể cả Ctrl-C: bỏ tin nhắn dang dở để lịch sử không lệch
            if self.s["history"] and self.s["history"][-1]["role"] == "user":
                self.s["history"].pop()
            raise
        self.s["history"].append({"role": "assistant", "content": reply})
        self.s["history"] = clean_history(self.s["history"])
        self.save()
        return reply

    # ---------- lệnh ----------
    def cmd_persona(self, arg):
        if not arg:
            lines = ["Tính cách hiện tại: " + self.persona_name(), ""]
            lines += ["/persona %s – %s" % (k, v[0]) for k, v in PERSONAS.items()]
            lines.append("Hoặc tự viết: /persona <mô tả>")
            return "\n".join(lines)
        if arg.lower() in PERSONAS:
            self.s["persona"], self.s["persona_text"] = arg.lower(), ""
        else:
            self.s["persona_text"] = clean_text(arg)[:MAX_PERSONA]
        self.save()
        return "✅ Đã đổi tính cách: " + self.persona_name()

    def cmd_model(self, arg):
        c = self.cfg()
        if not arg:
            return "Model hiện tại: %s (%s)" % (c["model"] or "(chưa chọn)", c["name"])
        if arg.lower() == "list":
            self.check_ready(dict(c, model=c["model"] or "x"))
            path = "/v1/models?limit=100" if c["kind"] == "anthropic" else "/models"
            r = http("GET", c["base"] + path, self.headers(c))
            items = (r.get("data") or r.get("models") or []) if isinstance(r, dict) else []
            ids = sorted(str(m.get("id") or m.get("name") or "") for m in items if isinstance(m, dict))
            ids = [i for i in ids if i]
            if not ids:
                return "Nhà cung cấp không trả về danh sách model. Tự gõ: /model <tên>"
            more = "\n…và %d model nữa" % (len(ids) - 40) if len(ids) > 40 else ""
            return "Model của %s:\n%s%s" % (c["name"], "\n".join(ids[:40]), more)
        name = arg.strip().strip("\"'`")
        if c["name"] == "gemini" and name.startswith("models/"):
            name = name[len("models/"):]
        if not MODEL_RE.match(name):
            raise BotError("Tên model không hợp lệ. Chỉ dùng chữ, số và . _ : / - (không khoảng trắng).")
        self.s["models"][c["name"]] = name
        self.save()
        return "✅ Model: %s (%s)" % (name, c["name"])

    def cmd_api(self, arg):
        toks = arg.split()
        if not toks:
            c = self.cfg()
            return "API: %s\nURL: %s\nModel: %s\nKey: %s\nĐổi: /api <%s|custom> [key] [url]" % (
                c["name"], c["base"] or "(chưa có)", c["model"] or "(chưa chọn)", mask(c["key"]),
                "|".join(PROVIDERS))
        name = toks[0].lower()
        if name not in PROVIDERS and name != "custom":
            near = difflib.get_close_matches(name, list(PROVIDERS) + ["custom"], 1)
            raise BotError("Không có '%s'.%s Chọn: %s, custom" % (
                name, " Ý bạn là '%s'?" % near[0] if near else "", ", ".join(PROVIDERS)))
        new_key = new_base = None
        wipe = False
        for t in toks[1:]:
            if t.lower() in ("xoa", "xóa", "clear"):
                wipe = True
            elif t.lower().startswith(("http://", "https://")):
                new_base = check_url(t)
            elif KEY_RE.match(t):
                new_key = t
            else:
                raise BotError("Không hiểu '%s'. Key phải là ký tự ASCII, không khoảng trắng, dài ≥ 8; "
                               "URL phải bắt đầu bằng https://" % self.redact(t)[:30])
        if wipe:
            self.s["keys"].pop(name, None)
            self.s["bases"].pop(name, None)
            self.save()
            return "✅ Đã xóa key và url đã lưu của %s." % name
        if name == "custom" and not (new_base or self.s["bases"].get("custom")):
            raise BotError("custom cần URL: /api custom https://host/v1 <key>")
        if new_key is None and name not in NO_KEY_NEEDED and not self.s["keys"].get(name) \
                and not os.environ.get(name.upper() + "_API_KEY") and self.ask_secret:
            try:
                typed = (self.ask_secret(name) or "").strip()
            except (EOFError, OSError):
                typed = ""
            if typed:
                if not KEY_RE.match(typed):
                    raise BotError("Key không hợp lệ (ASCII, không khoảng trắng, dài ≥ 8).")
                new_key = typed
        if new_key:
            self.s["keys"][name] = new_key
        if new_base:
            self.s["bases"][name] = new_base
        self.s["provider"] = name
        self.save()
        c = self.cfg()
        extra = ""
        if name not in NO_KEY_NEEDED and not c["key"]:
            extra = "\n⚠️ Chưa có key: gõ /api %s <key>" % name
        return "✅ Đang dùng %s · model %s · key %s%s" % (
            name, c["model"] or "(dùng /model để chọn)", mask(c["key"]), extra)

    def cmd_status(self):
        c = self.cfg()
        return "%s · %s · tính cách: %s · %d tin nhắn nhớ · key %s" % (
            c["name"], c["model"] or "(chưa chọn model)", self.persona_name(),
            len(self.s["history"]), mask(c["key"]))

    COMMANDS = ("persona", "model", "api", "reset", "status", "help", "start", "exit", "quit")

    def handle(self, text):
        """Nhận 1 tin nhắn, trả về câu trả lời. Không bao giờ ném lỗi (trừ Ctrl-C).
        Gắn vào Telegram/Discord/web cũng dùng hàm này."""
        with self.lock:
            try:
                out = self._handle(clean_text(str(text)).strip())
            except BotError as e:
                out = "⚠️ " + self.redact(str(e))
            except Exception as e:  # lưới an toàn cuối cùng
                out = "⚠️ Lỗi không mong đợi (%s): %s" % (type(e).__name__, self.redact(str(e))[:200])
            if self.notices:
                out = (out + "\n\n" if out else "") + "\n".join("ℹ️ " + n for n in self.notices)
                self.notices = []
            return out

    def _handle(self, text):
        if not text:
            return ""
        if not text.startswith("/"):
            if len(text) > MAX_INPUT:
                raise BotError("Tin nhắn dài %d ký tự, tối đa %d. Hãy chia nhỏ." % (len(text), MAX_INPUT))
            return self.chat(text)
        cmd, _, arg = text[1:].partition(" ")
        cmd, arg = cmd.lower(), arg.strip()
        if cmd == "persona":
            return self.cmd_persona(arg)
        if cmd == "model":
            return self.cmd_model(arg)
        if cmd == "api":
            return self.cmd_api(arg)
        if cmd == "reset":
            self.s["history"] = []
            self.save()
            return "✅ Đã xóa lịch sử chat."
        if cmd == "status":
            return self.cmd_status()
        if cmd in ("help", "start"):
            return HELP
        near = difflib.get_close_matches(cmd, self.COMMANDS, 1)
        return "Lệnh không có.%s Gõ /help" % (" Ý bạn là /%s?" % near[0] if near else "")


def main():
    for stream in (sys.stdout, sys.stderr, sys.stdin):
        try:
            stream.reconfigure(encoding="utf-8", errors="replace")
        except (AttributeError, ValueError):
            pass
    bot = Bot()
    bot.ask_secret = lambda name: getpass.getpass("Dán API key cho %s (ẩn khi gõ): " % name)
    print("Bot đầu tư AI · gõ /help để xem lệnh · /exit để thoát")
    print(bot.handle("/status"))
    while True:
        try:
            line = input("\nBạn> ")
        except (EOFError, KeyboardInterrupt):
            print()
            break
        if line.strip().lower() in ("/exit", "/quit"):
            break
        try:
            out = bot.handle(line)
        except KeyboardInterrupt:
            print("\n(đã hủy câu hỏi đó)")
            continue
        if out:
            print("\nBot> " + out)


if __name__ == "__main__":
    sys.exit(main())
