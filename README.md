<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Luau Pro Playground</title>

  <script src="https://unpkg.com/monaco-editor@0.45.0/min/vs/loader.js"></script>

  <style>
    body { margin:0; font-family:Arial; background:#0f172a; color:white; display:flex; flex-direction:column; align-items:center; }
    h1 { margin:12px; }
    #editor { width:92%; height:420px; border-radius:12px; overflow:hidden; }
    .bar { margin:8px; }
    button { margin:5px; padding:10px 18px; background:#38bdf8; border:none; border-radius:8px; cursor:pointer; font-weight:bold; }
    #output { width:92%; min-height:120px; background:#020617; border-radius:10px; padding:10px; color:#22c55e; font-family:monospace; white-space:pre-wrap; }
  </style>
</head>
<body>

<h1>Luau Pro Playground</h1>

<div id="editor"></div>

<div class="bar">
  <button onclick="runCode()">Run</button>
  <button onclick="clearOutput()">Clear</button>
</div>

<div id="output">Output / Errors...</div>

<script>
let editor;
let model;

require.config({ paths: { vs: 'https://unpkg.com/monaco-editor@0.45.0/min/vs' }});
require(['vs/editor/editor.main'], function () {

  // Load saved code from localStorage if exists
  const savedCode = localStorage.getItem('luau_code') || 'print("Hello")\nlocal Players = game:GetService("Players")';
  model = monaco.editor.createModel(savedCode, 'lua');

  editor = monaco.editor.create(document.getElementById('editor'), {
    model,
    theme: 'vs-dark',
    automaticLayout: true,
    fontSize: 14
  });

  // AUTO SAVE + Auto-add 'end'
  editor.onDidChangeModelContent(() => {
    let code = editor.getValue();

    // Auto-add 'end' for if/for/while
    const lines = code.split('\n');
    for (let i=0;i<lines.length;i++) {
      let line = lines[i].trim();
      if (/^(if|for|while).*then$/.test(line) && (i+1 >= lines.length || !lines[i+1].trim().startsWith('end'))) {
        lines.splice(i+1,0,'    -- auto end inserted');
        lines.splice(i+2,0,'end');
      }
    }
    const newCode = lines.join('\n');
    if(newCode !== code) editor.setValue(newCode);

    // SAVE TO localStorage so it persists across device shutdowns
    localStorage.setItem('luau_code', editor.getValue());

    validate();
  });

  // AUTOCOMPLETE
  monaco.languages.registerCompletionItemProvider('lua', {
    triggerCharacters: ['.', ':', '"'],
    provideCompletionItems: () => ({
      suggestions: [
        ...["Players","Workspace","ReplicatedStorage","RunService","UserInputService","TweenService","Lighting","StarterGui","SoundService","HttpService"].map(s => ({
          label: `game:GetService("${s}")`,
          kind: monaco.languages.CompletionItemKind.Function,
          insertText: `game:GetService("${s}")`
        })),
        { label:'LocalPlayer', kind:6, insertText:'game:GetService("Players").LocalPlayer' },
        { label:'Character', kind:6, insertText:'game:GetService("Players").LocalPlayer.Character' },
        { label:'Instance.new', kind:3, insertText:'Instance.new("${1:Part}")', insertTextRules:4 },
        { label:':FindFirstChild()', kind:2, insertText:':FindFirstChild("${1}")', insertTextRules:4 },
        { label:':WaitForChild()', kind:2, insertText:':WaitForChild("${1}")', insertTextRules:4 },
        { label:'print()', kind:3, insertText:'print(${1})', insertTextRules:4 },
        { label:'task.wait()', kind:3, insertText:'task.wait(${1})', insertTextRules:4 },
        { label:'.Touched', kind:2, insertText:'.Touched:Connect(function(hit)\n\t$0\nend)', insertTextRules:4 }
      ]
    })
  });

  validate();
});

// VALIDATION
function validate() {
  const code = editor.getValue();
  const lines = code.split('\n');
  const markers = [];

  lines.forEach((line, i) => {
    const ln = i + 1;
    if (line.includes('===')) markers.push({startLineNumber:ln,startColumn:1,endLineNumber:ln,endColumn:line.length+1,message:"Use '==' not '==='",severity:monaco.MarkerSeverity.Error});
    if (line.includes('console.log')) markers.push({startLineNumber:ln,startColumn:1,endLineNumber:ln,endColumn:line.length+1,message:"Use print() in Luau",severity:monaco.MarkerSeverity.Error});
    if (line.includes('Get:Service')) markers.push({startLineNumber:ln,startColumn:1,endLineNumber:ln,endColumn:line.length+1,message:"Did you mean game:GetService()",severity:monaco.MarkerSeverity.Warning});
  });

  monaco.editor.setModelMarkers(model,'owner',markers);
}

// RUN CODE
function runCode() {
  const out = document.getElementById('output');
  const code = editor.getValue();
  let output = [];
  let errors = [];

  code.split('\n').forEach((line, i) => {
    if(line.includes('===')) errors.push(`Line ${i+1}: use ==`);
    if(line.includes('console.log')) errors.push(`Line ${i+1}: use print()`);
    const m = line.match(/print\((.*)\)/);
    if(m) output.push(m[1].replace(/["']/g, ''));
  });

  if(errors.length) { out.style.color='#ef4444'; out.innerText='Errors:\n'+errors.join('\n'); }
  else { out.style.color='#22c55e'; out.innerText=output.join('\n')||'(no output)'; }
}

function clearOutput() { document.getElementById('output').innerText=''; }
</script>
</body>
</html>
