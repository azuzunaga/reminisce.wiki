Import statement
`import {stateToHTML } from 'draft-js-export-html';`

`stateToHTML(this.state.editorState.getCurrentContent())`
the above code will return a string of HTML with each [enter] giving a new <p>

Draft-JS has built in readOnly if you only want to display text on the Editor. readOnly is set to false by default. 

onChange and editorState are the only required fields but other useful fields are spellcheck, handleKeyCommand and onTab

`<Editor editorState={this.state.editorState}
  onChange={this.onChange}
  readOnly={!this.readOnly}
/>`