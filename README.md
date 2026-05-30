# nota
app for notes
"""
╔══════════════════════════════╗
║      NOTA — Notes App        ║
║  Elegant dark editor style   ║
╚══════════════════════════════╝

Run: python notes_app.py
Requires: Python 3.8+ (tkinter included)
"""

import tkinter as tk
from tkinter import ttk, messagebox, font as tkfont
import json
import os
import time
from datetime import datetime


DATA_FILE = os.path.join(os.path.expanduser("~"), ".nota_notes.json")

# ── Palette ──────────────────────────────────────────────────────────────────
C = {
    "bg":          "#0f1117",
    "sidebar":     "#161b27",
    "card":        "#1c2233",
    "card_hover":  "#232b40",
    "card_sel":    "#263354",
    "accent":      "#4f8ef7",
    "accent2":     "#7c5cfc",
    "text":        "#dde3f0",
    "text_dim":    "#6b7899",
    "text_faint":  "#3a4260",
    "border":      "#222840",
    "border_sel":  "#4f8ef7",
    "tag_bg":      "#1a2440",
    "danger":      "#e05c6b",
    "success":     "#3ecf8e",
    "entry_bg":    "#131825",
}


def load_notes():
    if os.path.exists(DATA_FILE):
        try:
            with open(DATA_FILE, "r", encoding="utf-8") as f:
                return json.load(f)
        except Exception:
            pass
    return []


def save_notes(notes):
    with open(DATA_FILE, "w", encoding="utf-8") as f:
        json.dump(notes, f, ensure_ascii=False, indent=2)


def ts_to_str(ts):
    dt = datetime.fromtimestamp(ts)
    now = datetime.now()
    if dt.date() == now.date():
        return dt.strftime("Today, %H:%M")
    elif (now - dt).days < 7:
        return dt.strftime("%A, %H:%M")
    else:
        return dt.strftime("%d %b %Y")


class NotaApp(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("NOTA")
        self.geometry("1100x720")
        self.minsize(800, 560)
        self.configure(bg=C["bg"])

        self.notes = load_notes()
        self.current_idx = None
        self._save_job = None
        self._search_job = None
        self._anim_alpha = 0

        self._setup_fonts()
        self._build_ui()
        self._refresh_list()

        if self.notes:
            self._select(0)

        self.protocol("WM_DELETE_WINDOW", self._on_close)
        self.bind("<Control-n>", lambda e: self._new_note())
        self.bind("<Control-d>", lambda e: self._delete_note())
        self.bind("<Control-f>", lambda e: self.search_var.set("") or self.search_entry.focus())

    # ── Fonts ─────────────────────────────────────────────────────────────────
    def _setup_fonts(self):
        self.font_title   = tkfont.Font(family="Georgia", size=22, weight="bold")
        self.font_body    = tkfont.Font(family="Courier New", size=13)
        self.font_item    = tkfont.Font(family="Georgia", size=11, weight="bold")
        self.font_date    = tkfont.Font(family="Courier New", size=9)
        self.font_preview = tkfont.Font(family="Courier New", size=10)
        self.font_label   = tkfont.Font(family="Georgia", size=10)
        self.font_logo    = tkfont.Font(family="Georgia", size=16, weight="bold")
        self.font_count   = tkfont.Font(family="Courier New", size=9)
        self.font_btn     = tkfont.Font(family="Georgia", size=11)
        self.font_search  = tkfont.Font(family="Courier New", size=11)

    # ── UI Build ───────────────────────────────────────────────────────────────
    def _build_ui(self):
        # Root grid
        self.grid_columnconfigure(1, weight=1)
        self.grid_rowconfigure(0, weight=1)

        self._build_sidebar()
        self._build_editor()

    def _build_sidebar(self):
        sidebar = tk.Frame(self, bg=C["sidebar"], width=300)
        sidebar.grid(row=0, column=0, sticky="nsew")
        sidebar.grid_propagate(False)
        sidebar.grid_rowconfigure(2, weight=1)
        sidebar.grid_columnconfigure(0, weight=1)

        # Logo strip
        top = tk.Frame(sidebar, bg=C["sidebar"], pady=18)
        top.grid(row=0, column=0, sticky="ew", padx=20)

        tk.Label(top, text="✦ NOTA", font=self.font_logo,
                 fg=C["accent"], bg=C["sidebar"]).pack(side="left")

        new_btn = tk.Label(top, text="＋", font=("Courier New", 20),
                           fg=C["accent"], bg=C["sidebar"], cursor="hand2")
        new_btn.pack(side="right")
        new_btn.bind("<Button-1>", lambda e: self._new_note())
        _hover(new_btn, C["accent2"], C["accent"])

        # Separator
        tk.Frame(sidebar, bg=C["border"], height=1).grid(row=1, column=0, sticky="ew")

        # Search
        search_frame = tk.Frame(sidebar, bg=C["sidebar"], pady=10, padx=14)
        search_frame.grid(row=1, column=0, sticky="ew", pady=(1, 0))

        tk.Label(search_frame, text="⌕ ", font=self.font_search,
                 fg=C["text_dim"], bg=C["sidebar"]).pack(side="left")

        self.search_var = tk.StringVar()
        self.search_entry = tk.Entry(
            search_frame, textvariable=self.search_var,
            font=self.font_search, bg=C["entry_bg"], fg=C["text"],
            insertbackground=C["accent"], relief="flat", bd=0,
            highlightthickness=0
        )
        self.search_entry.pack(side="left", fill="x", expand=True)
        self.search_var.trace_add("write", self._on_search)

        # Separator
        tk.Frame(sidebar, bg=C["border"], height=1).grid(row=2, column=0, sticky="ew")

        # List
        list_frame = tk.Frame(sidebar, bg=C["sidebar"])
        list_frame.grid(row=3, column=0, sticky="nsew")
        list_frame.grid_rowconfigure(0, weight=1)
        list_frame.grid_columnconfigure(0, weight=1)
        sidebar.grid_rowconfigure(3, weight=1)

        self.canvas = tk.Canvas(list_frame, bg=C["sidebar"],
                                highlightthickness=0, bd=0)
        scrollbar = tk.Scrollbar(list_frame, orient="vertical",
                                 command=self.canvas.yview)
        self.canvas.configure(yscrollcommand=scrollbar.set)

        self.canvas.grid(row=0, column=0, sticky="nsew")
        scrollbar.grid(row=0, column=1, sticky="ns")

        self.list_inner = tk.Frame(self.canvas, bg=C["sidebar"])
        self._list_window = self.canvas.create_window(
            (0, 0), window=self.list_inner, anchor="nw"
        )
        self.list_inner.bind("<Configure>", self._on_list_configure)
        self.canvas.bind("<Configure>", self._on_canvas_configure)
        self.canvas.bind_all("<MouseWheel>", self._on_mousewheel)

        # Footer count
        self.count_var = tk.StringVar()
        tk.Label(sidebar, textvariable=self.count_var, font=self.font_count,
                 fg=C["text_faint"], bg=C["sidebar"], pady=8).grid(
            row=4, column=0, sticky="ew"
        )

    def _build_editor(self):
        editor = tk.Frame(self, bg=C["bg"])
        editor.grid(row=0, column=1, sticky="nsew")
        editor.grid_rowconfigure(2, weight=1)
        editor.grid_columnconfigure(0, weight=1)

        # Top bar
        topbar = tk.Frame(editor, bg=C["bg"], pady=14, padx=28)
        topbar.grid(row=0, column=0, sticky="ew")

        self.title_var = tk.StringVar()
        self.title_entry = tk.Entry(
            topbar, textvariable=self.title_var,
            font=self.font_title, bg=C["bg"], fg=C["text"],
            insertbackground=C["accent"], relief="flat", bd=0,
            highlightthickness=0
        )
        self.title_entry.pack(side="left", fill="x", expand=True)
        self.title_var.trace_add("write", self._on_edit)

        # Delete btn
        del_btn = tk.Label(topbar, text="⌫ Delete", font=self.font_label,
                           fg=C["danger"], bg=C["bg"], cursor="hand2", padx=6)
        del_btn.pack(side="right", padx=(10, 0))
        del_btn.bind("<Button-1>", lambda e: self._delete_note())
        _hover(del_btn, "#ff8a93", C["danger"])

        # Meta bar
        self.meta_var = tk.StringVar(value="")
        meta = tk.Label(editor, textvariable=self.meta_var, font=self.font_date,
                        fg=C["text_dim"], bg=C["bg"], anchor="w", padx=28)
        meta.grid(row=1, column=0, sticky="ew")

        # Separator
        tk.Frame(editor, bg=C["border"], height=1).grid(row=1, column=0, sticky="ew", pady=(28, 0))

        # Body
        body_frame = tk.Frame(editor, bg=C["bg"])
        body_frame.grid(row=2, column=0, sticky="nsew", padx=0)
        body_frame.grid_rowconfigure(0, weight=1)
        body_frame.grid_columnconfigure(0, weight=1)

        self.body_text = tk.Text(
            body_frame,
            font=self.font_body, bg=C["bg"], fg=C["text"],
            insertbackground=C["accent"],
            relief="flat", bd=0, padx=28, pady=18,
            spacing1=4, spacing3=4,
            wrap="word",
            undo=True,
            highlightthickness=0,
            selectbackground=C["card_sel"],
            selectforeground=C["text"],
        )
        body_scroll = tk.Scrollbar(body_frame, command=self.body_text.yview)
        self.body_text.configure(yscrollcommand=body_scroll.set)
        self.body_text.grid(row=0, column=0, sticky="nsew")
        body_scroll.grid(row=0, column=1, sticky="ns")
        self.body_text.bind("<<Modified>>", self._on_body_modified)

        # Placeholder
        self._placeholder_active = False
        self.body_text.bind("<FocusIn>", self._hide_placeholder)
        self.body_text.bind("<FocusOut>", self._show_placeholder)

        # Status bar
        status = tk.Frame(editor, bg=C["sidebar"], pady=6, padx=20)
        status.grid(row=3, column=0, sticky="ew")

        self.word_var = tk.StringVar(value="")
        tk.Label(status, textvariable=self.word_var, font=self.font_count,
                 fg=C["text_faint"], bg=C["sidebar"]).pack(side="left")

        self.saved_var = tk.StringVar(value="")
        tk.Label(status, textvariable=self.saved_var, font=self.font_count,
                 fg=C["success"], bg=C["sidebar"]).pack(side="right")

        self._set_editor_state(False)

    # ── List ──────────────────────────────────────────────────────────────────
    def _refresh_list(self, query=""):
        for w in self.list_inner.winfo_children():
            w.destroy()

        q = query.lower().strip()
        shown = [
            (i, n) for i, n in enumerate(self.notes)
            if not q or q in n.get("title", "").lower() or q in n.get("body", "").lower()
        ]

        self.count_var.set(f"{len(shown)} note{'s' if len(shown) != 1 else ''}")

        if not shown:
            tk.Label(self.list_inner, text="No notes yet.\nPress ＋ to create one.",
                     font=self.font_preview, fg=C["text_faint"], bg=C["sidebar"],
                     justify="center", pady=40).pack(fill="x")
            return

        for orig_idx, note in shown:
            self._make_card(orig_idx, note)

    def _make_card(self, idx, note):
        selected = (idx == self.current_idx)
        bg = C["card_sel"] if selected else C["card"]
        border = C["border_sel"] if selected else C["border"]

        outer = tk.Frame(self.list_inner, bg=C["sidebar"], pady=3, padx=10)
        outer.pack(fill="x")

        card = tk.Frame(outer, bg=bg, pady=10, padx=14,
                        highlightthickness=1, highlightbackground=border,
                        cursor="hand2")
        card.pack(fill="x")

        title = note.get("title") or "Untitled"
        preview = note.get("body", "").replace("\n", " ")[:60]
        if len(note.get("body", "")) > 60:
            preview += "…"

        tk.Label(card, text=title, font=self.font_item,
                 fg=C["accent"] if selected else C["text"],
                 bg=bg, anchor="w").pack(fill="x")

        if preview:
            tk.Label(card, text=preview, font=self.font_preview,
                     fg=C["text_dim"], bg=bg, anchor="w",
                     wraplength=230, justify="left").pack(fill="x", pady=(2, 4))

        ts = note.get("updated", note.get("created", 0))
        tk.Label(card, text=ts_to_str(ts), font=self.font_date,
                 fg=C["text_faint"], bg=bg, anchor="w").pack(fill="x")

        for w in [card] + card.winfo_children():
            w.bind("<Button-1>", lambda e, i=idx: self._select(i))
            if not selected:
                w.bind("<Enter>", lambda e, c=card, ch=card.winfo_children():
                       [c.configure(bg=C["card_hover"])] +
                       [x.configure(bg=C["card_hover"]) for x in ch])
                w.bind("<Leave>", lambda e, c=card, ch=card.winfo_children():
                       [c.configure(bg=C["card"])] +
                       [x.configure(bg=C["card"]) for x in ch])

    def _on_list_configure(self, e):
        self.canvas.configure(scrollregion=self.canvas.bbox("all"))

    def _on_canvas_configure(self, e):
        self.canvas.itemconfig(self._list_window, width=e.width)

    def _on_mousewheel(self, e):
        self.canvas.yview_scroll(int(-1 * (e.delta / 120)), "units")

    # ── Note Actions ──────────────────────────────────────────────────────────
    def _select(self, idx):
        self.current_idx = idx
        note = self.notes[idx]
        self._set_editor_state(True)

        self.title_var.set(note.get("title", ""))
        self.title_entry.icursor("end")

        self.body_text.config(state="normal")
        self.body_text.delete("1.0", "end")
        body = note.get("body", "")
        if body:
            self.body_text.insert("1.0", body)
            self._placeholder_active = False
            self.body_text.config(fg=C["text"])
        else:
            self._show_placeholder()

        self.body_text.edit_reset()
        self.body_text.edit_modified(False)

        ts = note.get("updated", note.get("created", 0))
        self.meta_var.set(f"Last edited {ts_to_str(ts)}")
        self._update_word_count()

        self._refresh_list(self.search_var.get())

    def _new_note(self):
        now = time.time()
        note = {"title": "", "body": "", "created": now, "updated": now}
        self.notes.insert(0, note)
        save_notes(self.notes)
        self._select(0)
        self.title_entry.focus()

    def _delete_note(self):
        if self.current_idx is None:
            return
        if not messagebox.askyesno("Delete note",
                                   "Delete this note permanently?",
                                   icon="warning"):
            return
        self.notes.pop(self.current_idx)
        save_notes(self.notes)
        self.current_idx = None
        self._set_editor_state(False)
        self._refresh_list(self.search_var.get())
        if self.notes:
            self._select(0)

    def _set_editor_state(self, active):
        state = "normal" if active else "disabled"
        self.title_entry.config(state=state)
        self.body_text.config(state=state if active else "disabled")
        if not active:
            self.title_var.set("")
            self.meta_var.set("")
            self.word_var.set("")
            self.saved_var.set("")
            self.body_text.config(state="normal")
            self.body_text.delete("1.0", "end")
            self.body_text.insert("1.0", "Select or create a note →")
            self.body_text.config(fg=C["text_faint"], state="disabled")

    # ── Editing & Auto-save ───────────────────────────────────────────────────
    def _on_edit(self, *args):
        if self.current_idx is None:
            return
        self._schedule_save()

    def _on_body_modified(self, e):
        if not self.body_text.edit_modified():
            return
        if self._placeholder_active:
            return
        self._update_word_count()
        self._schedule_save()
        self.body_text.edit_modified(False)

    def _schedule_save(self):
        self.saved_var.set("● unsaved")
        if self._save_job:
            self.after_cancel(self._save_job)
        self._save_job = self.after(800, self._auto_save)

    def _auto_save(self):
        if self.current_idx is None:
            return
        note = self.notes[self.current_idx]
        note["title"] = self.title_var.get()
        if not self._placeholder_active:
            note["body"] = self.body_text.get("1.0", "end-1c")
        note["updated"] = time.time()
        # Re-sort by updated time
        self.notes.sort(key=lambda n: n.get("updated", 0), reverse=True)
        # Find new index
        for i, n in enumerate(self.notes):
            if n is note:
                self.current_idx = i
                break
        save_notes(self.notes)
        self.saved_var.set("✓ saved")
        self.meta_var.set(f"Last edited {ts_to_str(note['updated'])}")
        self._refresh_list(self.search_var.get())
        self.after(2000, lambda: self.saved_var.set(""))

    def _update_word_count(self):
        text = self.body_text.get("1.0", "end-1c")
        words = len(text.split()) if text.strip() else 0
        chars = len(text)
        self.word_var.set(f"{words} words · {chars} chars")

    # ── Placeholder ───────────────────────────────────────────────────────────
    def _show_placeholder(self, e=None):
        if self.current_idx is None:
            return
        content = self.body_text.get("1.0", "end-1c")
        if not content.strip():
            self.body_text.config(state="normal")
            self.body_text.delete("1.0", "end")
            self.body_text.insert("1.0", "Start writing…")
            self.body_text.config(fg=C["text_faint"])
            self._placeholder_active = True

    def _hide_placeholder(self, e=None):
        if self._placeholder_active:
            self.body_text.delete("1.0", "end")
            self.body_text.config(fg=C["text"])
            self._placeholder_active = False

    # ── Search ────────────────────────────────────────────────────────────────
    def _on_search(self, *args):
        if self._search_job:
            self.after_cancel(self._search_job)
        self._search_job = self.after(200, lambda: self._refresh_list(self.search_var.get()))

    # ── Close ─────────────────────────────────────────────────────────────────
    def _on_close(self):
        if self._save_job:
            self.after_cancel(self._save_job)
            self._auto_save()
        self.destroy()


# ── Helpers ───────────────────────────────────────────────────────────────────
def _hover(widget, color_on, color_off):
    widget.bind("<Enter>", lambda e: widget.config(fg=color_on))
    widget.bind("<Leave>", lambda e: widget.config(fg=color_off))


if __name__ == "__main__":
    app = NotaApp()
    app.mainloop()
