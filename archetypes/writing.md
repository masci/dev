---
title: {{ replace (substr .File.ContentBaseName 5) "-" " " | title }}
date: {{ .Date }}
tags: []
slug: {{ replace (substr .File.ContentBaseName 5) "_" "-" }}
---
