---
layout: post
title:  "How to Create a Blog with Jekyll"
date:   2026-03-02 22:55:11 -0300
categories: tutorial blog 01
---

# Welcome!

It sounded funny to me to **start a blog** with a tutorial to **how to create a blog.**

And that's it. My very first blog post. Here you will learn (or at least try) to create your own blog, too!

This blog was created using Jekyll, which is a static site generator (great for SEO and SSR I guess) made in Ruby. Honestly, I don't know how to code even the simplest line of code in Ruby. Maybe I chose Jekyll because of that.

In the course of this post, you will see that I am probably not going to be super straight-forward. You know... I am glad to be writing this and I want to enjoy my mental process, but feel free to skip all the talking and go to the tutorial, if you want to.

## First things first

In order to use Jekyll, you need to have **Ruby (version 2.7.0 or higher)**, **RubyGems**, **GCC** and **Make**.

_I am sorry about that, but I am not going to add the commands for each possible operational system, distro or whatever._

But considering the slightest that you, the reader, can use Arch Linux, specifically Manjaro, just like me, here is the commands I used:

**Did a full update first (important!)**
_sudo pacman -Syu_

**Install Ruby**
_sudo pacman -S ruby_

**Verify Ruby installation**
_ruby -v_
_gem -v_

If everything went well, you should see something like:

_ruby -v_
*ruby 3.4.8 (2025-12-17 revision 995b59f666) +PRISM [x86_64-linux]*

_gem -v_
*3.6.9*

## Installing Jekyll

### This can be a little tricky.

The installation command, which is even present in the [docs](https://jekyllrb.com/docs/), is the following:

**gem install jekyll bundler**

But this did not made the job in my case. After trying to create a project, I discovered that some dependencies were missing. Specifically ruby-erb. So I installed it.

**Install ruby-erb (command for manjaro linux, do your search)**
**sudo pacman -S ruby-erb**

After installiing ruby-erb, I needed to add gem binary to my _$PATH_, otherwise I would not be able to use the following CLI commands.

Be happy, now! I brought two options.
**Attention: replace the path in the commands below to the actual path you installed ruby, otherwise it won't work. Don't blame me.**

If your terminal is using _zsh_, run

_echo 'export PATH="$HOME/.local/share/gem/ruby/3.4.0/bin:$PATH"' >> ~/.zshrc_
_source ~/.zshrc_

If you are using _bash_, run

_echo 'export PATH="$HOME/.local/share/gem/ruby/3.4.0/bin:$PATH"' >> ~/.bashrc_
_source ~/.bashrc_

You can verify if everything is alright with:

_which jekyll_

This should result in something like:
_/home/luiz/.local/share/gem/ruby/3.4.0/bin/jekyll_

## Creating the app

### The fun can start now (maybe)

Well, the next step, since everything is installed is to just create your blog, be happy, write a lot of posts, earn 10 bazillion dollars in adsense, become famous, be cancelled, etc... Right?

_Maybe._

In my case, none of that happened.

The command to create your brand new project with Jekyll is:

_jekyll new blog-name_

But when _I_ ran it, I got an error regarding to permissions.

**Bundler::PermissionError: There was an error while trying to write to**
**Bundler: `/usr/lib/ruby/gems/3.4.0/cache`. It is likely that you need to grant write**
**Bundler: permissions for that path.**

And after some research, the solution for my problem was:

**Entering my project folder**
_cd blog-name_

**Setting up this configuration**
_bundle config set --local path 'vendor/bundle'_

**Installing the bundle (I think?)**
_bundle install_

**And then boom, I was able to run the app**
_bundle exec jekyll serve_

By default, the app runs on **http://localhost:4000**. If you access it, you will be able to see a simple demo page with some instructions, examples, and even links to get to know more about Jekyll.

Honestly, I know that this post will not feel very technically deep. It is because it is not. I know nothing about Ruby, Jekyll, Gems, etc. This is pretty much a exploration I am sharing with anyone who wants to read it.

In the next steps, my plan is to learn how to configure this app and serve it, probably using a free host option or my simple VPS, since I think it is absurd to pay services to host something as simple as a blog when I can host it even on a freaking old phone.

I would probably give you a "goodbye" and a "see you later" now but since this post is being written in a moment the blog is not even hosted yet, the next posts will probably come up altogether.

Either way, hope you enjoyed this brief adventure.

I will try to make the next ones better. Try.
