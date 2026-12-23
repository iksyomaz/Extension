<template>
	<template v-if="inputContainer && editorRef">
		<ChatInput :key="editorKey" :anchor-el="inputContainer" :editor="editorRef" />
	</template>
</template>

<script setup lang="ts">
import { ref, toRaw } from "vue";
import { useMutationObserver } from "@vueuse/core";
import { declareModule } from "@/composable/useModule";
import ChatInput from "@/site/kick.com/modules/chat-input/ChatInput.vue";

const { markAsReady } = declareModule<"KICK">("chat-input", {
	name: "Chat Input",
	depends_on: [],
});

const editorRef = ref<Kick.Lexical.LexicalEditor | null>(null);
const editorKey = ref(0);
const inputContainer = ref<HTMLDivElement | null>(null);

const EDITOR_SELECTOR = "#channel-chatroom #chat-input-wrapper .editor-input";

type EditorElement = HTMLDivElement & { __lexicalEditor?: Kick.Lexical.LexicalEditor };

function isVisible(el: Element): boolean {
	const rect = el.getBoundingClientRect();
	return rect.width > 0 && rect.height > 0;
}

// Kick is an SPA: the chatroom (and its Lexical editor) is created deep in the tree only once a channel
// is opened, and re-created on every channel switch while the previous one may linger hidden in the DOM.
// Always resolve the editor that is currently on screen.
function resolveEditor(): void {
	const inputs = Array.from(document.querySelectorAll<EditorElement>(EDITOR_SELECTOR)).filter(
		(el) => !!el.__lexicalEditor,
	);
	const input = (inputs.length > 1 ? inputs.find(isVisible) : undefined) ?? inputs[0] ?? null;

	const wrapper = input?.closest<HTMLDivElement>("#chat-input-wrapper") ?? null;
	const editor = input?.__lexicalEditor ?? null;

	if (inputContainer.value !== wrapper) {
		inputContainer.value = wrapper;
	}

	if (toRaw(editorRef.value) !== editor) {
		editorRef.value = editor;
		editorKey.value++;
	}
}

let resolveScheduled = false;
function scheduleResolveEditor(): void {
	if (resolveScheduled) return;
	resolveScheduled = true;

	requestAnimationFrame(() => {
		resolveScheduled = false;
		resolveEditor();
	});
}

resolveEditor();
useMutationObserver(document.body, scheduleResolveEditor, { childList: true, subtree: true });

function appendText(text: string) {
	const editor = toRaw(editorRef.value);
	if (!editor) return;

	editor.focus(() => {
		editor.update(() => {
			const state = editor.getEditorState();
			const root = state._nodeMap.get("root") as Kick.Lexical.RootNode;

			const TextNode = editor._nodes.get("text")?.klass as typeof Kick.Lexical.TextNode;
			const ParagraphNode = editor._nodes.get("paragraph")?.klass as typeof Kick.Lexical.ParagraphNode;

			const lastChild = root.getLastChild();
			const newNode = new TextNode(text);

			if (lastChild instanceof ParagraphNode) {
				const content = lastChild.getTextContent();
				lastChild.append(newNode);

				if (content.length !== 0 && !content.endsWith(" ")) {
					newNode.insertBefore(new TextNode(" "));
				}

				newNode.insertAfter(new TextNode(" "));
				lastChild.selectEnd();
			} else {
				const paragraph = new ParagraphNode();
				paragraph.append(newNode);
				paragraph.selectEnd();
				root.append(paragraph);
			}
		});
	});
	editor.blur();
}

defineExpose({
	appendText,
	container: inputContainer,
});

markAsReady();
</script>
