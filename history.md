# Add facebook AppID
- [앱등록가이드](https://firebase.google.com/docs/auth/web/facebook-login)
  http://jinbroing.tistory.com/135

- [앱등록페이지](https://developers.facebook.com/docs/apps/register)

# Authentication
상황)
firebase 관리자 화면에서 Authentication 에 user데이터가 기록 되는 반면, 
database 노드에는 기록 되지 않았다.

해결)
redux에서 userProfile 설정 
```
const config = {
  userProfile: 'users', // firebase root where user profiles are stored
  enableLogging: false, // enable/disable Firebase's database logging
};

const createStoreWithFirebase = compose(
  reduxFirebase(fbConfig, config),
)(createStore);

```
[createUser](http://react-redux-firebase.com/docs/api/props-firebase.html#createuser)
```
        this.props.firebase.createUser(
            {
                email: this.state.id,
                password: this.state.pw,
                signIn: true
            },
            {
                username: 'nick1',
                imgs: 'http://lorempixel.com/200/200/?111'
            }
        );
```