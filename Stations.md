# Stations (State Machine)

A **station** is a string stored in `laragram_sessions.station` that tracks where the user is in a multi-step conversation flow.

## How it works

1. Each user has a current station (default: `'start'`).
2. A route with `->from('station_name')` only matches users currently at that station.
3. `BotResponse::redirect('next_station')` sets the station written on the next response.
4. The station is persisted by the `LogSession` listener after each request.

## Example flow

```php
// routes/laragram/routes.php

// Entry point — matches any user at any station
$collection->get('message')
           ->contains('/start')
           ->call([OnboardingController::class, 'start']);

// Step 1 — only matches users at station 'awaiting_name'
$collection->get('message')
           ->from('awaiting_name')
           ->call([OnboardingController::class, 'saveName']);

// Step 2 — only matches users at station 'awaiting_email'
$collection->get('message')
           ->from('awaiting_email')
           ->call([OnboardingController::class, 'saveEmail']);
```

```php
// OnboardingController.php

public function start(BotRequest $request, User $user): BotResponse
{
    return $this->response
        ->text('What is your name?')
        ->redirect('awaiting_name');   // move user to next step
}

public function saveName(BotRequest $request, User $user): BotResponse
{
    // $request->get('text') contains the user's reply
    return $this->response
        ->text('Now enter your email:')
        ->redirect('awaiting_email');
}

public function saveEmail(BotRequest $request, User $user): BotResponse
{
    return $this->response
        ->text('Registration complete!')
        ->redirect('start');           // return to initial station
}
```

## Multiple stations in one route

A route can match users coming from several stations:

```php
$collection->get('message')
           ->from(['menu', 'submenu'])
           ->contains('/back')
           ->call([MenuController::class, 'main']);
```

## Notes

- With `auth.driver = array` the station is always `'start'` and is never persisted.
- To reset a user's station, redirect them to `'start'`.
- Prune expired sessions with `php artisan laragram:session:prune`.
- **State is per-(user, chat, forum topic).** Each member keeps an independent station in each chat, and in each topic within a forum — so a flow in a group never collides with the same user's flow in a private chat. See [Group Chats & Forum Topics](Group-Chats-and-Topics).

## Scenes — the higher-level alternative

For multi-step forms and wizards (validation, back navigation, conditional steps, a completion handler), reach for [**Scenes**](Scenes) instead of wiring stations by hand. A scene is built on top of stations but manages the whole flow for you.
