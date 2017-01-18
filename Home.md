## Installation
You can check [[this page|Installation]]!

## Troubleshooting
You can check [[this page|Troubleshooting]]!

'''
You have new mail in /var/mail/kinoshitakazunori
kika-pc:spary_react kinoshitakazunori$ npm start

> test_react@1.0.0 start /Users/kinoshitakazunori/pastoraldog/corgi_samurai/spary_react
> webpack-dev-server --port 4000

 http://localhost:4000/webpack-dev-server/
webpack result is served from /
content is served from public
Hash: 396f0bfb9d565b6f60f0
Version: webpack 1.14.0
Time: 450ms

ERROR in ./src/index.js
Module build failed: SyntaxError: Unexpected token (22:3)

  20 | 	render () {
  21 | 		return (
> 22 | 			<div>
     | 			^
  23 | 				<TodoInput onAddToDo={this.onAddToDo.bind(this)}/>
  24 | 				<TodoList onDeleteToDo={this.onDeleteToDo.bind(this)} todos={this.state.todos}/>
  25 | 			</div>

webpack: bundle is now VALID.
'''