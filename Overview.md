[React native docs](https://reactnative.dev/)  
  
React native expands on the [react web framework](https://reactjs.org/).  
React is a component based ui framework which allows for easy composition as well as mixing of programmatic concepts with declarative uis.  

Many frameworks have started to follow the trend of a react style way of building uis.  
  
Take for example an ember component where we have a template and a component   
`loading.hbs`
```
<LoadingSpinner />
```
`loading-spinner.hbs`
```
<div class="sk-folding-cube">
  <div class="sk-cube1 sk-cube"></div>
  <div class="sk-cube2 sk-cube"></div>
  <div class="sk-cube4 sk-cube"></div>
  <div class="sk-cube3 sk-cube"></div>
</div>
{{yield}}
```
`LoadingSpinner.js`
```
import { classNames } from '@ember-decorators/component';
import Component from '@ember/component';

@classNames('loading-spinner')
export default class LoadingSpinner extends Component {}
```

Or an Android example where we have an xml file 
`Activity.xml`
```
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">

    <data>
        <variable
             name="username"
             type="com.logrocket.Model.User" />
    </data>

    <androidx.constraintlayout.widget.ConstraintLayout 
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <TextView
            android:id="@+id/text_name"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@{username.name}"                     // Declaration
            app:layout_constraintBottom_toBottomOf="parent"
            app:layout_constraintLeft_toLeftOf="parent"
            app:layout_constraintRight_toRightOf="parent"
            app:layout_constraintTop_toTopOf="parent" />

    </androidx.constraintlayout.widget.ConstraintLayout>
</layout>
```
  
React consolidates all of these into a single file  

```
class ShoppingList extends React.Component {
  render() {
    return (
      <div className="shopping-list">
        <h1>Shopping List for {this.props.name}</h1>
        <ul>
          <li>Instagram</li>
          <li>WhatsApp</li>
          <li>Oculus</li>
        </ul>
      </div>
    );
  }
}
```

We can see that we have a render function which tells how to display this components as well as data binding here with the `{this.props.name}`

Looking at other frameworks of recent, we can see this pattern shift happening as well.  

Jetpack compose
```
@Composable
fun MessageCard(msg: Message) {
    Text(text = msg.author)
    Text(text = msg.body)
}

@Preview
@Composable
fun PreviewMessageCard() {
    MessageCard(
        msg = Message("Colleague", "Hey, take a look at Jetpack Compose, it's great!")
    )
}
```

Swift ui
```
struct AlbumDetail: View {
	var album: Album

	var body: some View {
		List(album.songs) { song in 
			HStack {
				Image(album.cover)
				VStack(alignment: .leading) {
					Text(song.title)
					Text(song.artist.name)
						.foregroundStyle(.secondary)
				}
			}
		}
	}
}
```

As well as flutter
```
class FullScreenView extends StatelessWidget {
  const FullScreenView({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Full-screen Flutter'),
      ),
      body: const Contents(showExit: true),
    );
  }
}
```

Where we have moved our ui logic alongside our programming logic and created many components that we can compose around.
  

React native takes this concept and moves it also to a multi-platform approach where we can build once and get support on multiple operating systems i.e. ios + android

