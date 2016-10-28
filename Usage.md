How to install and use line-gcal-bot.

[[Read in japanese|Usage_ja]]

1. Install [direnv](https://github.com/direnv/direnv) (e.g. brew install direnv)
1. Register Google Cloud Platform
1. Create new project and note project's ID
1. Register LINE Messaging API(LMA) and edit Webhook URL (e.g. https://gae-project-id.appspot.com/callback)
1. Note LMA's "Channel Secret" and "Channel Access Token"
1. Store your LMA's QR code as qrcode.png
1. Install sdk (e.g. brew install app-engine-go-64 )
1. Clone this repository
1. "go get <libraries>"
1. Move qrcode.png to app/img/
1. Edit app/index.html
1. Create "app/line.env"
1. "goapp serve" then access to "http://localhost:8080"
1. "goapp deploy -application <gae-project-id> -version 1" then access to https://<gae-project-id>.appspot.com

## Prepare

## Install

## Deploy

## Usage
