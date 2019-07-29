코드 작성 과정 중 발생할 수 있는 문제들

=====

Q. Unity에서 Create에서 ML agent가 나오지 않을 때

A. Agent 혹은 Academy 스크립트를 프리팹에 적용하셨는지 확인해보시고, Compile Error가 나지 않았는지 확인해주세요

=====

Q. `import tensorflow`에서 `numpy.core.multiarray failed to import` 에러 시

A. `pip install --upgrade numpy` 를 통해 numpy를 최신버전으로 업데이트 해주세요

=====

Q. LINUX 운영체제에서 텐서보드에 값이 올라가지 않는 경우 

A. 코드 내부 `Write_Summary` 함수 가장 마지막에 `self.Summary.flush()` 코드를 넣어주세요! 
`    def Write_Summray(self, reward, loss, success, game_level, episode):
        self.Summary.add_summary(
            self.sess.run(self.Merge, feed_dict={self.summary_loss: loss,
                                                 self.summary_reward: reward,
                                                 self.summary_success: success,
                                                 self.summary_game_level: game_level}), episode)
        self.Summary.flush()`

=====